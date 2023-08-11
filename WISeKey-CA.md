WISeKey is providing a full set of DV, OV and EV certs over ACME. 

```
acme.sh  --server wisekey_dv  --issue  -d example.com  -d www.example.com ........
```
`--server wisekey_dv` is the default value for this fork of acme.sh and is not required.
 
The accepted servers are:
`wisekey_dv`, `wisekey_test_dv`, `wisekey_ov`, `wisekey_test_ov`, `wisekey_ev`, `wisekey_test_ev`

Please contact WISeKey to get your EAB Credentials:

Next:

1.  Register an account:

```sh
acme.sh  --register-account  \
              -m  my@example.com   \
             --eab-kid  xxxxxx     --eab-hmac-key  xxxxxxxx
```

And also register an ECDSA account:

```sh
acme.sh  --register-account  \
          -m  my@example.com   \
          --eab-kid  xxxxxx     --eab-hmac-key  xxxxxxxx   --ecc
```

2. Then you can issue certs with `--server` parameter:

```sh
acme.sh --issue  -d example.com  --dns dns_cf

```
Or, issue an ECDSA cert:

```
acme.sh --issue  -d example.com  --dns dns_cf  -k  ec-256
```


