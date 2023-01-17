[EA is deprecating Origin](https://www.ea.com/en-gb/news/ea-app) and replacing it with [EA Desktop](https://www.ea.com/ea-app). In doing so, they changed how information is stored, and the previous method used by [Origin](https://github.com/erri120/GameFinder/wiki/Origin) does not work anymore. Instead of storing files as plain HTTP queries, EA has decided to **encrypt** their files. I went ahead and **broke this encryption** and will explain how you can do the same (it's very easy).

**Note:** this is not the only way of finding games installed with EA Desktop. Check the section [Alternatives](#alternatives) for more information.

## Breaking the Encryption

### Overview

Let's start by talking about the encrypted file itself. It is located at `C:\ProgramData\EA Desktop\530c11479fe252fc5aabc24935b9776d4900eb3ba58fdc271e0d6229413ad40e\IS` and you can grab my encrypted file from [GitHub](https://github.com/erri120/GameFinder/blob/6199b82c488760879c570efdd1b2ed7cde28de16/tests/GameFinder.StoreHandlers.EADesktop.Tests/files/IS_erri120.encrypted). I will be using [CyberChef](https://gchq.github.io/CyberChef/) to walk you through everything.

Here is a simple [Hexdump](https://gchq.github.io/CyberChef/#recipe=To_Hexdump(16,true,false,false)) of the input:

![Hexdump of the first 224 bytes](./assets/EA_Encryption_Hexdump.png)

AS you can see, the input contains some hash at the beginning and then an encrypted section. As a side note: the [Shannon Entropy](https://gchq.github.io/CyberChef/#recipe=Drop_bytes(0,64,false)Entropy('Shannon%20scale')) is a good measure to identify if something the input is structured or unstructured:

![Visualization of the Shannon Scale on the input](./assets/EA_Encryption_Shannon_Entropy.png)

The section after the hash in the input file has a Shannon Entropy of `7.965`, which suggests it's either encrypted or compressed.

The input is encrypted using [AES](https://www.nist.gov/publications/advanced-encryption-standard-aes) with a key size of 256 bits in the _Cipher Block Chaining_ (CBC) mode that requires an _Initialization Vector_ (IV) of 128 bits. You can use [this CyberChef link](https://gchq.github.io/CyberChef/#recipe=Drop_bytes(0,64,false)AES_Decrypt(%7B'option':'Hex','string':'01B42F0E7E3B32E7C4251BC38FA2AE2EDB8DC26498E5B73E2A92AC9E8FFCB4F4'%7D,%7B'option':'Hex','string':'84EFC4B836119C20419398C3F3F2BCEF6FC52F9D86C6E4E8756AEC5A8279E492'%7D,'CBC','Raw','Raw',%7B'option':'Hex','string':''%7D,%7B'option':'Hex','string':''%7D)&input=YWxsVXNlcnNHZW5lcmljSWQ) to see the decryption in action:

![Screenshot of CyberChef that shows the input fully decrypted](./assets/EA_Encryption_Decrypted.png)

### Key and IV generation

```mermaid
graph TD
    allUsersGenericId & IS --> allUsersGenericIdIS[allUsersGenericId + IS]
    hardwareInfo[Hardware Information] --> |SHA1| hardwareInfoHash[Hardware Info Hash]
    allUsersGenericIdIS & hardwareInfoHash --> combine[allUsersGenericIdIS + Hardware Info Hash] --> |SHA3 256| KEY
    allUsersGenericIdIS --> |SHA3 256| IV
```

This flowchart displays the process of generating the Key and IV. As you can see, the **key is unique** for each user and the **IV is not unique**.

## Alternatives
