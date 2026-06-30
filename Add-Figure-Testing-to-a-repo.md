# Adding figure test to a new repo.

1. Create, update, and merge CircleCI config to a branch (see sunpy core repo for example https://github.com/sunpy/sunpy/tree/9998761bc4f05b58d0b426102a571ca89481da05/.circleci)
1. Configure project on CircleCI
1. Generate password less ssh key
   ```
   ssh-keygen -t ed25519 -C -f <path/name_of_key> -N ""
   ```
1. Get the hex fingerprint of the key
   ```
   ssh-keygen -E md5 -lf <path/name_of_key>
   
   256 MD5:74:5c:fa:fa:2e:fd:89:80:2e:ce:25:d4:d2:f5:7c:71
1. Add the public key to the figure test repo deploy keys
  https://github.com/sunpy/sunpy-figure-tests/settings/keys
1. Add the private key to CircleCI project deploy keys
1. Update the following entries in the CircleCI `config.yml` hex fingerprint above 
   ```
   GIT_SSH_COMMAND: ssh -i ~/.ssh/id_rsa_<bare hex fingerprint>
   GIT_SSH_COMMAND: ssh -i ~/.ssh/id_rsa_745cfafa2efd89802ece25d4d2f57c71
   
   fingerprints: "<hex fingerprint>"
   fingerprints: "74:5c:fa:fa:2e:fd:89:80:2e:ce:25:d4:d2:f5:7c:71"
   ```

   
