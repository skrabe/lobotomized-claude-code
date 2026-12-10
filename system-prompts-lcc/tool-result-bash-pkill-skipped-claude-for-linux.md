<!--
name: 'Bash pkill: skipped Claude for Linux PID'
description: >-
  stderr printed by the shell-snapshot pkill wrapper on Linux when it skips the
  Claude desktop process.
ccVersion: 2.1.340
-->
      printf '%s\n' "$_cc_found" | LC_ALL=C command sed -n 's/^\([1-9][0-9]\{0,6\}\) .*/\1/p' 2>/dev/null | command /bin/sh -c 'set +e -C; umask 077; f=/proc/self/fd/3; { n="$(command mktemp -u -p /dev/shm)" && command exec 3> "$n" && command rm -f -- "$n" && [ -f "$f" ] && echo >| "$f"; } 2>/dev/null || exit 125; echo "pkill: skipped PID $0 to keep Claude for Linux running." >&2; s=1; while [ $s -lt 2 ] && read -r p; do case ",$0," in *",$p,"*) continue ;; esac; echo "$p" >| "$f"; command pkill -F "$f" "$@" </dev/null; r=$?; [ $r = 1 ] || s=$r; done; exit $s' "$_cc_app" ${1+"$@"} || _cc_status=$?
