# Creating Accounts with Geth
Lucky for us, the developers who created Geth made the CLI navigation easy to use. To create an account with Geth, you should type this into your Command Prompt:
```
C:>geth account new
Your new account is locked with a password. Please give a password. Do not forget this password.
Passphrase: *Enter your Password Here*
Repeat Passphrase: *Remember your password*
Address: {Your address will be here}

```
To create an account with Ethereum's Testnet, type this into your command Prompt
```
C:>geth --testnet account new
Your new account is locked with a password. Please give a password. Do not forget this password.
Passphrase: *Enter your Password Here*
Repeat Passphrase: *Remember your password*
Address: {Your address will be here}

```
To see the accounts that you have created within Geth (not testnet), type this into your command prompt:

```
C:>geth account list
Account #0: {Your address Here} keystore://C:\Your file location

```

To see the accounts that you have created within Testnet, type this into your command prompt:
```
C:>geth --testnet account list
Account #0: {Your address Here} keystore://C:\Your file location

```
