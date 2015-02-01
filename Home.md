Welcome to the WinNFSdBinary wiki!

***

1. Download binary from here [WinNFSdBinary](https://github.com/dziad/WinNFSdBinary).

2. Add your WinNFSd path to Windows PATH.

3. Add Firewall exception for WinNFSd binary.

4. Install vagrant plugin
    
        $ vagrant plugin install vagrant-winnfsd

5. Set sync_type in your config.yaml ( PuPHPet users ).

Example:

     ahqIsvsC7Tma:
       owner: ''
       group: ''
       source: ./
       target: /var/www/example.local.com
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

6. Enjoy it!