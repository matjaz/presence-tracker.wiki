# Install nodeJS on Raspberry Pi.

## Download
Go to https://nodejs.org/en/download/ and download correct ARM binary (ARMv6 for RPi1 and zero).

    wget https://nodejs.org/dist/v4.4.1/node-v4.4.1-linux-armv6l.tar.xz

## Install package

    tar -xzf node-v4.4.1-linux-armv6l.tar.xz
    cd node
    sudo dpkg -i node_latest_armhf.deb

## Verify installed version.
If node is not found open new ssh session.

    node -v

## ARP scan
If you want to use arpscan provider you need `arp-scan` binary.
Install it using

    sudo apt-get install arp-scan

Continue with [tracker install instructions](https://github.com/matjaz/presence-tracker#setup).

## Troubleshooting

If you get error `npm ERR! tar.unpack error` try clearing npm cache.

    npm cache clean
