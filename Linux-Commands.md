# Common Commands

## Make file executable
`chmod +x <filename>`

## Get IP address
`ip -4 addr | grep -oP '(?<=inet\s)\d+(\.\d+){3}'`
`ifconfig`
`ip addr show`

## Get hostname
`hostname`

## Check if port in use
`nc -zv localhost 80`

## View path env variable
`echo $PATH`

## Appending to the path env 
`export path/folder:$PATH`

## Speed Test
`speedtest --secure --simple`

## Top Processes
`ps -e -o cmd,%cpu,%mem --sort=-%cpu | head -n 6`

## Network usage

`sudo nethogs`

## View CPU Info

`lscpu`

## View disks
(get disk name eg "sdb" from this command to use in the parted commands, below)\
`lsblk `

## Find disk space - largest files

`du -h / | grep '[0-9\,]\+G'`

## Clean up unused packages

`sudo apt autoclean`

## Create partition table on USB drive
`parted /dev/sdb  mklabel gpt`\
`parted /dev/sdb  mkpart primary 0% 100%`\
`mkfs.ext4  /dev/sdb1`

## OS Version
`lsb_release -a`

## Backup Dropbox to USB Drive

`cp -rv "Dropbox/" "/media/mark/My Book/Data/"`

## Convert iOS HEIC image

`heif-convert IMG_0493.HEIC monitor2.jpg`