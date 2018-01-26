
# Login

Login procedure for SeaDataCloud VRE Jupyterhub for DIVAnd:
Note: this is a test site and it is rebooted during developments.

1. Verify your B2DROP email and password at https://b2drop.eudat.eu . For additional security consider to make an app password (see below).
2. Go to https://hub-test.oceanbrowser.net/hub/login
3. Login with your email and password (or app password)
4. Click on "New" (on the right) and select Julia 0.6.2
5. As test, paste the following

```
include("/home/jovyan/.julia/v0.6/divand/examples/divand_simple_example.jl")
```

6. Hit Control-Enter to execute

Note the first time, it takes a bit because the code is compiled in the background but every
subsequent call is much faster. 

## App password

B2DROP (based on Nextcloud) allows to make a password for an application which can be revoked at any time.

* Login to B2DROP (https://b2drop.eudat.eu)
* Click on the settings icon and select "Personal".
* Under Security, create new app-password. Keep this password as it will be shown only once.




<!--  LocalWords:  Login SeaDataCloud VRE Jupyterhub DIVAnd
 -->
