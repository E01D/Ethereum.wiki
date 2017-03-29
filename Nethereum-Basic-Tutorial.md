# Nethereum Basic Tutorial

Hello all, if you have reached this page then you probably would like to learn the basics of Nethereum. This is step by step directions based on Juan Blanco's tutorial with a few modification since the language has changed since he made the video.

## Step 1: Create a Smart Contract using Solidity

The first thing that you should do is open up Visual Studio Code & download Solidity. (View>Command Palette>Install Extensions>Solidity). After Solidity is installed, change your current editor to a .sol file. Mine is "Test.sol". Then write the code below: 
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
After the code is written, compile the new contract: (View>Command Palette>Compile Solidity Smart Contract). After the contract is compiled, a test.bin and a test.abi file have been created. 

## Step 2: Install Nethereum

The next step is to open Visual Studio and create a new project. After the project has been created, download &install Nethereum.web3 & Nethereum.Geth from NuGet. 

## Step 3: Create a Transaction

Now that you have installed the required dependences, it is time to create and mine (verify) that transaction on a testchain. Using the code below, you can run and verify a simple transaction 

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

            var senderAddress = "0x12890d2cce102216644c59daE5baed380d84830c";
            var password = "password";
            var abi = @"[{""constant"":false,""inputs"":[{""name"":""val"",""type"":""int256""}],""name"":""multiply"",""outputs"":[{""name"":""d"",""type"":""int256""}],""payable"":false,""type"":""function""},{""inputs"":[{""name"":""multiplier"",""type"":""int256""}],""payable"":false,""type"":""constructor""}]";
            var byteCode = "0x60606040523415600b57fe5b6040516020806100ac83398101604052515b60008190555b505b6079806100336000396000f300606060405263ffffffff60e060020a6000350416631df4f14481146020575bfe5b3415602757fe5b60306004356042565b60408051918252519081900360200190f35b60005481025b9190505600a165627a7a7230582078a3eded5c478525337867479bd6ffd45fe64ae9969c72144c73a4af136e3c920029";
            var multiplier = 7;
            var web3Geth = new Web3Geth("http://192.168.1.102:8545");
            var unlockAccountResult = await web3Geth.Personal.UnlockAccount.SendRequestAsync(senderAddress, password, 120);
            Assert.True(unlockAccountResult);
            var TransactionHash = await web3Geth.Eth.DeployContract.SendRequestAsync(abi,byteCode, senderAddress,multiplier);
            var mineResult = await web3Geth.Miner.Start.SendRequestAsync(6);
            Assert.True(mineResult);
            var receipt = await web3Geth.Eth.Transactions.GetTransactionReceipt.SendRequestAsync(TransactionHash);
            while (receipt == null)
            {
                Thread.Sleep(5000);
                receipt = await web3Geth.Eth.Transactions.GetTransactionReceipt.SendRequestAsync(TransactionHash);

            }

            var contractAddress = receipt.ContractAddress;
            var contract = web3Geth.Eth.GetContract(abi, contractAddress);
            var multiplyFunction = contract.GetFunction("multiply");
            var result = await multiplyFunction.CallAsync<int>(7);
            Assert.Equal(49, result);
        }

    }
}
```