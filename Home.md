Welcome to the WinNFSdBinary wiki!

    $ vagrant plugin install vagrant-winnfsd

Set sync_type in your config.yaml

Example:

     ahqIsvsC7Tma:
                owner: ''
                group: ''
                source: ./
                target: /var/www/ginnel.local.com
                sync_type: 'nfs'
                rsync:
                    auto: 'false'
            souz8ll50UMa:
                owner: ''
                group: ''
                source: ~/.ssh
                target: /host-ssh
                sync_type: 'nfs'
                rsync:
                    auto: 'false'
