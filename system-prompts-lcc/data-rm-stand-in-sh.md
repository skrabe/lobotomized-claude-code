<!--
name: 'Data: rm stand-in script'
description: >-
  Shell stand-in for rm in hosted sessions whose refusal message reaches the
  model through Bash output.
ccVersion: 2.1.340
-->
#!/bin/sh
# Stand-in for rm, first on PATH in hosted sessions, and for a command whose removals are checked when it runs (src/utils/shell/rmGuard.ts).
# Apart from shell builtins, the only program it runs is the next rm on PATH. It records fixed codes only, never a path or command text.
set +euxv  # bash run as sh turns these on from an exported SHELLOPTS: -e would let a failed write stop rm, and -x and -v would print paths.
set +f  # An exported noglob would hide a folder's entries.
unset -f cd echo kill printf shopt test  # bash run as sh takes exported functions.
case "${BASH_VERSION-}" in 3.*) ;; *) unset -f '[';; esac  # Version 3.2 in POSIX mode rejects this name.
words=__RM_GUARD_WORDS__
outcome=__RM_GUARD_OUTCOME__
refuse=__RM_GUARD_REFUSE__
left=__RM_GUARD_KEEP__
checked=0
[ -z "$left" ] || checked=1
own=__RM_GUARD_OWN__
many=20
newline='
'

is_system_folder() {
  case "$1" in
    /|/bin|/boot|/dev|/etc|/lib|/lib32|/lib64|/libx32|/nix|/nix/store|/opt|/proc|/run|/sbin|/srv|/sys|/usr|/var|/var/lib) return 0;;
    /usr/bin|/usr/sbin|/usr/lib|/usr/lib32|/usr/lib64|/usr/libexec|/usr/lib/x86_64-linux-gnu|/usr/lib/aarch64-linux-gnu) return 0;;
    /usr/local|/usr/share|/usr/include) return 0;;
  esac
  # Shells, libc and the loader, by exact name, with or without /usr: other files in these folders can be the user's own.
  case "${1#/usr}" in
    /bin/sh|/bin/bash|/bin/dash) return 0;;
    /lib/x86_64-linux-gnu/libc.so.6|/lib/aarch64-linux-gnu/libc.so.6|/lib64/libc.so.6) return 0;;
    /lib/x86_64-linux-gnu/ld-linux-x86-64.so.2|/lib/aarch64-linux-gnu/ld-linux-aarch64.so.1) return 0;;
    /lib64/ld-linux-x86-64.so.2|/lib64/ld-linux-aarch64.so.1|/lib/ld-linux-aarch64.so.1) return 0;;
  esac
  return 1
}

# With checked=1: the paths to keep, one a line, each with the folders above it.
keep=$newline/$newline
left=$left$newline
while [ -n "$left" ]; do
  k=${left%%"$newline"*}
  left=${left#*"$newline"}
  while :; do
    case "$k" in /?*) ;; *) break;; esac
    case "$keep" in *"$newline$k$newline"*) break;; esac
    keep=$keep$k$newline
    k=${k%/*}
  done
done

# A path in $keep, by -ef since another spelling can name the same folder, or a drive or what is at its top (MOUNTED_DRIVE_PATH_RE in BashTool/pathValidation.ts).
is_kept() {
  case "$1" in
    /[Vv]olumes/*/*/*|/System/Volumes/*/*/*|/media/*/*/*/*|/run/media/*/*/*/*|/mnt/[a-zA-Z]/*/*) ;;
    /[Vv]olumes/*|/System/Volumes|/System/Volumes/*|/media/*|/run/media|/run/media/*|/mnt/[a-zA-Z]/*) return 0;;
    /mnt/*/*) ;;
    /mnt/*) return 0;;
  esac
  [ -d "$1" ] && [ ! -L "$1" ] || return 1
  left=${keep#"$newline"}
  while [ -n "$left" ]; do
    [ ! "$1" -ef "${left%%"$newline"*}" ] || return 0
    left=${left#*"$newline"}
  done
  return 1
}

counts() { [ -L "$1" ] || [ -d "$1" ] || [ -s "$1" ]; }

# Whether the operands directly inside kept folder $1, $2 entries of which $3 are folders, cover what `*` or `*/` matches there.
# Empty files do not count, as `rm -rf * >log` makes log after * is expanded. A lone folder counts only with its slash ($4).
covers_kept_folder() {
  # And what `.*` matches: $5 hidden entries, from two up or with a folder among them ($6).
  if [ "$5" -gt 1 ] || [ "$6" = 1 ]; then
    entries=0
    for entry in "${1%/}"/.[!.]* "${1%/}"/..?*; do
      if counts "$entry"; then entries=$((entries + 1)); fi
    done
    [ "$5" -lt "$entries" ] || return 0
  fi
  entries=0
  folders=0
  for entry in "${1%/}"/*; do
    case "${entry##*/}" in .*|-*) continue;; esac
    counts "$entry" || continue
    entries=$((entries + 1))
    [ ! -d "$entry" ] || [ -L "$entry" ] || folders=$((folders + 1))
  done
  [ "$2" -gt 0 ] || return 1
  [ "$2" -lt "$entries" ] || return 0
  [ "$3" -gt 0 ] && [ "$3" -ge "$folders" ] && { [ "$3" -gt 1 ] || [ "$4" = 1 ]; }
}

# Prints a rank from 0 (nothing to note) to 8; the case below names each. The worst operand decides.
# A many_ rank means at least $many operands in a row directly inside that folder. This moves to each folder to resolve links, so it runs in a subshell.
worst_rank() {
  worst=0
  # macOS finds /usr/LOCAL as /usr/local, and its sh is bash by default. Another sh has no shopt, and must not find one on PATH.
  [ "$checked" = 0 ] || PATH=/dev/null shopt -s nocasematch
  note() { [ "$1" -le "$worst" ] || worst=$1; }
  options_over=0
  last_dir=
  last_real=
  run_parent=
  run=0
  tallies=0
  tally=0
  here=
  # In a deleted folder cd -P . still succeeds: dash and ash leave PWD empty, and bash sets it to a dot.
  if cd -P . 2>/dev/null; then case "$PWD" in /*) here=$PWD;; esac; fi
  for a in "$@"; do
    if [ "$options_over" = 0 ]; then
      # BSD rm takes a -word after its first path as a path, and one with a slash can lead through a link.
      case "$a" in --) options_over=1; continue;; -*/*) [ "$checked" = 1 ] || continue;; -?*) continue;; esac
    fi
    case "$a" in
      '') continue;;
      /*) p=$a;;
      *) if [ -z "$here" ]; then note 6; continue; fi; p=$here/$a;;
    esac
    # bash keeps a leading // through cd and pwd, and it would match no name below.
    while :; do case "$p" in //*) p=${p#/};; *) break;; esac; done
    slash=0
    while :; do case "$p" in /) break;; */) slash=1; p=${p%/};; *) break;; esac; done
    base=${p##*/}
    dir=${p%/*}
    [ -n "$dir" ] || dir=/
    # GNU and BSD rm refuse a path ending in . or .., so such an operand removes nothing. With checked=1 it counts as the folder it names.
    case "$base" in .|..) if [ "$checked" = 1 ]; then slash=1; else continue; fi;; esac
    # With a trailing slash rm follows a link, so the whole path is resolved, last part included.
    if [ "$slash" = 1 ] || [ -z "$base" ]; then dir=$p; base=; fi
    if [ "$dir" != "$last_dir" ]; then
      last_dir=$dir
      resolved=1
      if [ "$checked" = 0 ]; then
        if cd -P -- "$dir" 2>/dev/null; then last_real=$PWD; else last_real=$dir; fi
      else
        # Each from the folder rm runs in: a link through /proc/self/cwd leads elsewhere from another.
        last_real=$(cd -P -- "$dir" 2>/dev/null && printf '%s.' "$PWD")
        case "$last_real" in /*) last_real=${last_real%.};; *) last_real=$dir resolved=0;; esac
      fi
      while :; do case "$last_real" in //*) last_real=${last_real#/};; *) break;; esac; done
    fi
    # rm can reach by a short relative path what is too long to resolve in full. It can't empty a folder that may not be entered.
    if [ "$resolved" = 0 ] && { [ -e "$a" ] || [ -L "$a" ]; } && { [ "$slash" = 0 ] || [ -x "$a" ]; }; then note 6; fi
    if [ -n "$base" ]; then
      full=${last_real%/}/$base
      parent=$last_real
    else
      full=$last_real
      parent=${full%/*}
      [ -n "$parent" ] || parent=/
    fi
    case "$full" in
      /) note 5;;
      /home|/root) note 3;;
      *) if is_system_folder "$full"; then note 3; fi;;
    esac
    # This script's own folder, what is in it, and the folders above it: without this script, a loop's next rm would go unchecked.
    case "$full" in "$own"|"$own"/*) note 2;; esac
    case "$own" in "$full"/*) note 2;; esac
    if [ "$parent" = "$run_parent" ]; then
      run=$((run + 1))
    else
      run_parent=$parent run=1 tally=0
      # One tally for each kept folder, as a link among `*/`'s matches leads out of the row. eval is given only numbers.
      if [ "$checked" = 1 ] && is_kept "$parent"; then
        tally=$tallies
        while [ "$tally" -gt 0 ] && eval "[ \"\$kept_$tally\" != \"\$parent\" ]"; do tally=$((tally - 1)); done
        if [ "$tally" = 0 ]; then
          tally=$((tallies += 1))
          eval "kept_$tally=\$parent entries_$tally=0 folders_$tally=0 slash_$tally=0 hidden_$tally=0 hidden_folder_$tally=0"
        fi
      fi
    fi
    # Whatever the parent is: a second mount of a kept folder can be anywhere.
    if [ "$checked" = 1 ] && { [ "$parent" = / ] || is_kept "$full"; }; then note 8; fi
    if [ "$tally" -gt 0 ]; then
      case "${full##*/}" in -*) ;; .*)
        if counts "$full"; then : $((hidden_$tally += 1)); fi
        if [ -d "$full" ] && [ ! -L "$full" ]; then : $((hidden_folder_$tally = 1)); fi;; *)
        if counts "$full"; then : $((entries_$tally += 1)); fi
        if [ -d "$full" ] && [ ! -L "$full" ]; then : $((folders_$tally += 1)) $((slash_$tally |= slash)); fi;;
      esac
    fi
    if [ "$run" -ge "$many" ] && is_system_folder "$parent"; then
      if [ "$parent" = / ]; then note 4; else note 1; fi
    fi
  done
  while [ "$tallies" -gt 0 ]; do
    if eval "covers_kept_folder \"\$kept_$tallies\" \$entries_$tallies \$folders_$tallies \$slash_$tallies \$hidden_$tallies \$hidden_folder_$tallies"; then note 7; fi
    tallies=$((tallies - 1))
  done
  echo "$worst"
}

# Search from after this file's last PATH entry: an rm wrapper listed before that entry would call this script again.
# The entries ahead of this file come last, for an rm that only they hold.
run_next_rm() {
  # Match this file by its path text first: -ef touches every entry's rm on disk, so a dead mount listed after the rm that will run could hang this script.
  # -ef stays for a call by a path that no entry spells.
  for same in = -ef; do
    left=$PATH:
    walked=
    after=$left
    before=
    found=
    while [ -n "$left" ]; do
      d=${left%%:*}
      left=${left#*:}
      if [ "${d:-.}/rm" "$same" "$0" ]; then after=$left; before=$walked; found=1; else walked=$walked$d:; fi
    done
    [ -z "$found" ] || break
  done

  # exec by name, so that rm's own messages still begin "rm:", with PATH cut so that the name finds this rm.
  # The rm found may be another session's stand-in, which then does the same.
  left=$after$before
  kept=
  while [ -n "$left" ]; do
    d=${left%%:*}
    left=${left#*:}
    if [ -x "${d:-.}/rm" ] && [ ! -d "${d:-.}/rm" ]; then
      PATH=$kept$d${left:+:${left%:}}
      exec rm "$@"
    fi
    kept=$kept$d:
  done
  printf '%s\n' 'rm: command not found' >&2
  exit 127
}

# The subshell keeps every cd away from where rm runs. Where it can't start, at a session's task limit, the shell exits with 2, or 254 under bash, and rm runs unchecked.
# bash also comes here on a fatal signal, with $? at 0, and then rm must not run. With checked=1 no rm runs unchecked.
[ "$checked" = 1 ] || trap 'case $? in 2|254) trap - EXIT; run_next_rm "$@";; esac' EXIT
rank=$(worst_rank "$@") 2>/dev/null
check_status=$?
trap - EXIT

tell='tell the user what you were trying to do.'
next="Don't remove that another way: $tell"
case "$rank" in
  8)
    reason=kept_folder why='the home folder, a working folder, a drive, something directly inside /, or a folder that holds one'
    next="Don't remove that another way. If you meant another path, such as when a variable was empty, check what the path comes out as, and name the one you meant in full in an rm of its own. Otherwise $tell";;
  7)
    reason=all_of_kept_folder why='everything, nearly everything, or every folder directly inside the home folder, a working folder, a drive, or a top-level folder'
    next="A file or folder that you or the user made and that you meant to remove can still go: name it by its full path in an rm of its own. Don't clear out the folder that holds these paths another way: $tell";;
  6)
    reason=no_working_folder why="a relative path, and the working folder is gone or can't be reached"
    next="To go on, name each path in full, starting with /. Don't remove these paths another way: $tell";;
  5) reason=root why='the root folder';;
  4) reason=many_root_entries why='many items directly inside the root folder';;
  3)
    reason=system_folder why='a system folder or file'
    next="To remove files you or the user made, name only those in a new rm. Don't remove a system path another way: $tell";;
  2) reason=own_folder why="Claude Code's rm check, or a folder that holds it";;
  1)
    reason=many_system_folder_entries why='many items directly inside a system folder'
    next="If you or the user made these files, remove them in rm calls of fewer than $many each. Don't remove anything else, in batches or any other way: $tell";;
  *) reason=;;
esac
# A signal that ended only the subshell leaves $rank empty, which must not read as a safe rm.
[ "$check_status" -le 128 ] || reason=check_stopped
case "$checked:$rank" in
  0:*|1:[0-8]) ;;
  *) reason=check_stopped; [ "$check_status" -ne 0 ] || check_status=1;;
esac

# Written before anything is removed: this rm may delete the words file, and the shell with it. Past a file-size limit the write would kill this shell.
trap '' XFSZ
{
  if [ -f "$words" ]; then
    [ -s "$words" ] || printf 'first_rm_seen\n' >>"$words"
    [ -z "$reason" ] || printf '%s_%s\n' "$outcome" "$reason" >>"$words"
  fi
} 2>/dev/null
trap - XFSZ

# With checked=1 the rest of the line may use the same wrong path, so a refusal ends it: the line's shell leads a process group of its own (Shell.ts).
# KILL, because a shell can trap TERM and go on. An rm in another group, as under timeout, ends only that group.
refused() {
  trap '' PIPE XFSZ  # A failed write must not end this script before the kill.
  printf '%s\n' "$2" >&2
  if [ "$checked" = 1 ]; then
    printf '%s\n' 'Claude Code tried to stop the command here. Check what ran before you retry.' >&2
    kill -s KILL 0
  fi
  exit "$1"
}

# A command such as xargs may have run other rm calls, so these messages must not claim that nothing at all was removed.
if [ "$reason" = check_stopped ] && [ "$refuse" = 1 ]; then
  refused "$check_status" "This rm did not run, so none of its paths were removed: a signal stopped Claude Code's rm check. Try again, with fewer paths if that happens again."
fi
if [ -n "$reason" ] && [ "$refuse" = 1 ]; then
  refused 1 "Only this rm was refused, and none of its paths were removed: it named $why. $next"
fi

run_next_rm "$@"
