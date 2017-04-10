# How To Mine Ethereum with Ethminer
### Step 1 - Download and UnZip Geth
* Geth can be found at: https://github.com/ethereum/go-ethereum/releases
* Unzip Geth and move the program to your Program Files
### Step 2 - Run Geth
* Run Geth by first opening up a command prompt (press windows key, then type cmd, and press enter)  
  
Change directory to C:\ by typing cd\ and hitting enter:
```
C:\Users\Bennett Farley>cd\
```
Your display should read C:\>
```
C:\>
```
Now, navigate to your Program Files folder by typing 'cd prog' and pressing tab after to auto complete.
```
C:\>cd prog
```
**TAB**
```
C:\>cd Program Files
```
Your Command Prompt should now look like this:
```
C:\Program Files>
```
Type 'Geth' and hit tab again
```
C:\Program Files>Geth
```
Finally, to run Geth, just hit enter!

### Step 3 - Create Geth Account
* In the same prompt type ‘Geth account new’. It should look like “C:\>Geth account new” and press enter.
* Now enter in a password. **Remember this password as this will create a new wallet. If you lose the password you will lose your mining rewards.**
### Step 4 - Start Sync Process
* Type ‘geth --rpc --fast --cashe=1024’. This will sync your computer with the current blockchain and may take awhile depending on computer & internet speed.
### Step 5 - Download Ethminer
* Etheminer can be found at https://www.cryptocompare.com/mining/guides/how-to-mine-ethereum/
* It will download as cpp-ethminer.
* Go through set-up wizard
### Step 6 - Navigate
* Open new command prompt while the other one is syncing
* type 'cd prog' and press enter
* Type cd cpp and press tab until you find C\: cd cpp-ethminer
* Press enter
### Step 7 - Start Mining
* Your terminal output should look like C:\>Program Files\cpp-ethminer\
* If Geth has finished syncing, type ‘ethminer -G’ to start mining with your GPU