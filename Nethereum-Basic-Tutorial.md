# Nethereum Basic Tutorial

Hello all, if you have reached this page then you probably would like to learn the basics of Nethereum. This is step by step directions based on Juan Blanco's tutorial with a few modification since the language has changed since he made the video.

## Step 1: Create a Smart Contract using Solidity

The first thing that you should do is open up Visual Studio Code & download the Solidity extensions. (View>Command Palette>Install Extensions>Solidity). After Solidity is installed, change your current editor to a .sol file. Mine is "Test.sol". Then write the code below: 
```C#
contract test {
    int _multiplier;

    function test(int multiplier){
        _multiplier = multiplier;
    }

    function multiply(int val) returns (int d) {
        return val * _multiplier;
    }
}
```
After the code is written, compile the new contract: (View>Command Palette>Compile Solidity Smart Contract). After the contract is compiled, a test.bin and a test.abi file should have been created. 

## Step 2: Install Nethereum

The next step is to open Visual Studio and create a new project. After the project has been created, install Nethereum.web3 & Nethereum.Geth from NuGet. 

## Step 3: Setting up Testchain

Next, you need to create a test chain by downloading the Nethereum Master files from Juan Blanco. This repository can be found here: <https://github.com/Nethereum/Nethereum>. You will also need to download Geth from Ethereum's website. Geth can be found here: <https://geth.ethereum.org/downloads/>. After downloading both programs, copy all of the Geth files and paste them into the Nethereum Master folder labeled "testchain". My file location to paste the Geth files looks like this:
```
C:\Users\Bennett Farley\Desktop\Nethereum-master\Nethereum-master\testchain
```

After pasting them to the testchain folder, you will need to edit the startgeth.bat file. The .bat file looks like this when opened with notepad++:

```c#
RD /S /Q %~dp0\devChain\geth\chainData
RD /S /Q %~dp0\devChain\geth\dapp
RD /S /Q %~dp0\devChain\geth\nodes
del %~dp0\devchain\geth\nodekey

geth.exe  --datadir=devChain init genesis_dev.json
geth.exe --mine --rpc --networkid=39318 --cache=2048 --maxpeers=0 --datadir=devChain  --rpccorsdomain "*" --rpcapi "eth,web3,personal,net,miner,admin,debug" --ipcapi "eth,web3,personal,net,miner,admin" --verbosity 0 console  

```

However, for .bat file to execute you will need to remove 3 '/' that are on the first 3 lines. For example, instead of the line reading RD /S /Q %~dp0\devChain\geth\chainData, it should read RD /S /Q %~dp0devChain\geth\chainData. **Note: Only the '/' between %~dp0 and devChain need to be removed.** The .bat file will look like this when complete:

```shell
RD /S /Q %~dp0devChain\geth\chainData
RD /S /Q %~dp0devChain\geth\dapp
RD /S /Q %~dp0devChain\geth\nodes
del %~dp0\devchain\geth\nodekey

geth.exe  --datadir=devChain init genesis_dev.json
geth.exe --mine --rpc --networkid=39318 --cache=2048 --maxpeers=0 --datadir=devChain  --rpccorsdomain "*" --rpcapi "eth,web3,personal,net,miner,admin,debug" --ipcapi "eth,web3,personal,net,miner,admin" --verbosity 0 console  

```
## Step 4: Using Geth --Attach (Optional)

Using Visual Studio, Visual Studio Code, and Geth all at the same time can slow down your PC speed. To stop this from happening you can actually run Geth on a separate computer, and "attach" your primary PC to the alternate PC's test chain. For this to work, you will need:
* a different, but close computer
* the ability to modify the .bat file again

To speed up the process, refer to step 3 when initially setting up the test chain on the new computer. After setting up the test chain, open up the .bat file in notepad++. Right now, the notepad should read like this:
```
RD /S /Q %~dp0devChain\geth\chainData
RD /S /Q %~dp0devChain\geth\dapp
RD /S /Q %~dp0devChain\geth\nodes
del %~dp0\devchain\geth\nodekey

geth.exe  --datadir=devChain init genesis_dev.json
geth.exe --mine --rpc --networkid=39318 --cache=2048 --maxpeers=0 --datadir=devChain  --rpccorsdomain "*" --rpcapi "eth,web3,personal,net,miner,admin,debug" --ipcapi "eth,web3,personal,net,miner,admin" --verbosity 0 console  

```

Now, you can remove --mine to reduce the amount of workload the CPU will have to perform. **This is optional.** Your notepad should now look like this: 
```
RD /S /Q %~dp0devChain\geth\chainData
RD /S /Q %~dp0devChain\geth\dapp
RD /S /Q %~dp0devChain\geth\nodes
del %~dp0\devchain\geth\nodekey

geth.exe  --datadir=devChain init genesis_dev.json
geth.exe --rpc --networkid=39318 --cache=2048 --maxpeers=0 --datadir=devChain  --rpccorsdomain "*" --rpcapi "eth,web3,personal,net,miner,admin,debug" --ipcapi "eth,web3,personal,net,miner,admin" --verbosity 0 console  

```
_**Note: you can turn on the miner function again in the Command Prompt by using Geth --miner**_


Finally, give the initial PC the ability to attach by inserting `--rpcaddr "0.0.0.0"`. Your notepad should now read:



```
RD /S /Q %~dp0devChain\geth\chainData
RD /S /Q %~dp0devChain\geth\dapp
RD /S /Q %~dp0devChain\geth\nodes
del %~dp0\devchain\geth\nodekey

geth.exe  --datadir=devChain init genesis_dev.json
geth.exe --rpc --rpcaddr "0.0.0.0" --networkid=39318 --cache=2048 --maxpeers=0 --datadir=devChain  --rpccorsdomain "*" --rpcapi "eth,web3,personal,net,miner,admin,debug" --ipcapi "eth,web3,personal,net,miner,admin" --verbosity 0 console  

```
## Step 5: Attaching Primary Computer (Optional)

Since your secondary computer is now running the testchain, this should free up disk space on your primary computer. To attach your primary computer to your secondary computer's test chain, open up a Command Prompt on your primary computer & navigate to Geth. My Command Prompt looks like this:

```
C:\Program Files\Geth>

```
To attach your computer, simply type <geth --attach https://ALTERNATE.PC.IP.ADDRESS:8545. It should look like this, but with your alternate computer's IP address: 
```
C:\Program Files\Geth>geth --attach https://192.168.1.102:8545

```
**NOTE: IF YOU DO NOT USE YOUR SECONDARY COMPUTER'S IP ADDRESS, THIS WILL FAIL.**
## Step 6: Create a Transaction

Now that you have installed the required dependencies, and started your test chain, it is time to create and mine (verify) that transaction on a test chain. Using the code below, you can run and verify a simple transaction. Since this is a test transaction, technically this is a 'call' method and will require a test case to be run. Juan Blanco uses XUnit, but we use NUnit. Just make sure you download one of the two from NuGet to ensure that the program works. **Note: There are commented lines throughout the code below explaining why each line or lines of code are typed**

```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using Nethereum.Hex.HexTypes;
using Nethereum.Geth;
using System.Threading;
using NUnit;
using NUnit.Framework;
using Assert = Xunit.Assert;

namespace NethereumTutorials
{
    [TestFixture]
    public class TestClass
    {
        [Test]
        public async Task ShouldBeAbleToDeployAContract()
        {
            //Create a new Variable that will act as the Sender's address
            var senderAddress = "0x12890d2cce102216644c59daE5baed380d84830c";
            //Create a variable that will be the password, for the sake of being easy, I named it password
            var password = "password";
            //This abi variable is very important. After creating the variable, go to the smart contract that was created earlier and copy the entire contents of the .abi file into a word doc and replace all of the " with "".
            var abi = @"[{""constant"":false,""inputs"":[{""name"":""val"",""type"":""int256""}],""name"":""multiply"",""outputs"":[{""name"":""d"",""type"":""int256""}],""payable"":false,""type"":""function""},{""inputs"":[{""name"":""multiplier"",""type"":""int256""}],""payable"":false,""type"":""constructor""}]";
            //The byte code can be found in the smart contract file that was created earlier that ends with .bin. Copy the entire address here and use the prefix 0x
            var byteCode = "0x60606040523415600b57fe5b6040516020806100ac83398101604052515b60008190555b505b6079806100336000396000f300606060405263ffffffff60e060020a6000350416631df4f14481146020575bfe5b3415602757fe5b60306004356042565b60408051918252519081900360200190f35b60005481025b9190505600a165627a7a7230582078a3eded5c478525337867479bd6ffd45fe64ae9969c72144c73a4af136e3c920029";
            //create a new variable that will be mulitplied if the transaction is recieved.
            var multiplier = 7;
            //Sync up with your TestChain
            var web3Geth = new Web3Geth("http://localhost:8545");
            //Send the pack
            var unlockAccountResult = await web3Geth.Personal.UnlockAccount.SendRequestAsync(senderAddress, password, 120);
            Assert.True(unlockAccountResult);
         
            var transactionHash = await web3Geth.Eth.DeployContract.SendRequestAsync(abi,byteCode, senderAddress,multiplier);
            //Mine the transaction to confirm the transaction was recieved
            var mineResult = await web3Geth.Miner.Start.SendRequestAsync(6);
            Assert.True(mineResult);
            var receipt = await web3Geth.Eth.Transactions.GetTransactionReceipt.SendRequestAsync(transactionHash);
            //If the transaction is not recieved, wait 5000 milliseconds (5 Seconds) before 
            while (receipt == null)
            {
                Thread.Sleep(5000);
                receipt = await web3Geth.Eth.Transactions.GetTransactionReceipt.SendRequestAsync(transactionHash);

            }
           //Stop the mining process
           mineResult = await web3.Miner.Stop.SendRequestAsync();
            Assert.True(mineResult);

            var contractAddress = receipt.ContractAddress;
            var contract = web3Geth.Eth.GetContract(abi, contractAddress);
            //after the entire transaction takes place multiply the numbers
            var multiplyFunction = contract.GetFunction("multiply");
            //Numbers will equal 49 if true. 
            var result = await multiplyFunction.CallAsync<int>(7);
            Assert.Equal(49, result);
        }

    }
}

```