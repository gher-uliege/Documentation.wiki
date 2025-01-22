* Configuration folder is `/home/username/.ssh` on Linux or `c:\Users\USERNAME\.ssh` on Windows
* The folder should contain:
     * the private SSH key (e.g. `id_rsa.ceci`), only readable by the user. On Linux you run:

`chmod 600 ~/.ssh/id_rsa.ceci`

  On Windows you follow the instructions [here](https://superuser.com/a/1296046).


* ssh `config` file (without file extention) as genenerated by https://www.ceci-hpc.be/sshconfig.html