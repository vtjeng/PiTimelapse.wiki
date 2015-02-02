## `rsync`

Firstly, we need to [generate an SSH key](https://help.github.com/articles/generating-ssh-keys/), consisting of an identification and a public key.

Change the permissions (`chmod`) on your identification (the generic name will be `id_rsa`) to `600`. [Help if you can't do it.](http://superuser.com/questions/397288/using-cygwin-in-windows-8-chmod-600-does-not-work-as-expected)

Add your public key (generic name `id_rsa.pub`) to the `.ssh/authorized_keys` file in your Raspberry Pi.

Run the following command. Don't miss out on the `*` - it specifies that you want to copy all the files contained in that directory!

    rsync --remove-source-files -ut -e 'ssh -i /path/to/identification' --progress user_name@ip_address:/path/to/source/directory/* '/path/to/destination/directory/'
