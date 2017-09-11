### Does iota1k use IOTAs to send messages?

No, sending messages does not use IOTAs. You can use a seed that has zero balance to send messages. 

At this early stage it would be a good idea to ONLY use seeds that have no balance, just because this is new software. iota1k uses the same platform ([Electron](https://electron.atom.io/)), the same javascript libraries (iota.lib.js, iota.crypto.js, ccurl.interface.js) and the same ccurl implementation (https://github.com/iotaledger/ccurl) that the official wallet uses, so it should be just as safe as the wallet. But since iota1k does not require a balance, there is no need to use a seed that has a balance.

**The roadmap includes plans to allow users to send IOTAs to contacts in the app. Sending messages will always be free.**

***

### How does iota1k work?

When you create an account in iota1k, there is an NTRU public/private key pair created on the the machine that you are using. NTRU is generally considered to be a quantum-resistant encryption technology. Both keys are stored in an encrypted file on that machine. The seed that you used to log in to iota1k is the encryption key for the file, so the private key is only usable by the owner of that seed. The public key is then published on the Tangle as a transaction bundle. The transactions are sent to the first address of the seed and tagged with a 27-tryte findprint of the public key. This 27-tryte fingerprint is the part of your iota1k account address after the "@" character and is how other iota1k users can send messages to you.  


***

### How can I see the transactions that iota1k creates?

Right now this is a little tricky unless you have development skills, but it is possible. Currently all transactions - the public key and all messages to that account - are sent to first tangle address that is associated with the seed. So you could login to another app, such as the official wallet, and generate a 'receive address'. This will be the same address that all iota1k transactions will be attached to. You can then use a tool like iota.tips to search for that address to see all the transactions.

**The roadmap includes plans make this information more accessible from within iota1k.**

***

### Can I access my messages from another machine?

This is possible but complicated. All account, contact and message data is stored in encrypted files on the machine. If you copied those files file to another machine that had iota1k installed, you could then login on that other machine and see your account, contacts and messages.

More information is at https://github.com/xx10t4/iota1k/wiki/User-data

**The roadmap includes plans to allow users to easily sync their accounts across multiple machines.**