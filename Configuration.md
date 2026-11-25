To use the axis switch in Steam, create a file `hori-switch.sh` and copy this code 
``#!/bin/bash`
`for f in /sys/bus/hid/drivers/hid-hori-control-systems/*0F0D:017A*/swap; do`
    `[ -w "$f" ] && echo on > "$f"`
`done`

`"$@"`
`EXIT_CODE=$?`

`for f in /sys/bus/hid/drivers/hid-hori-control-systems/*0F0D:017A*/swap; do`
    `[ -w "$f" ] && echo off > "$f"`
`done`

`exit $EXIT_CODE`

in it. Save the file in your home dir, make the file executable and add the and paste the following into the Steam launch options: `sh ~/path/to/your/hori-switch.sh %command%` 