### Does iotalk use IOTAs to send messages?

No, sending messages does not use IOTAs. You can use a seed that has zero balance to send messages. 

At this early stage it would be a good idea to ONLY use seeds that have no balance, just because this is new software. iotalk uses the same platform ([Electron](https://electron.atom.io/)), the same javascript libraries (iota.lib.js, iota.crypto.js, ccurl.interface.js) and the same ccurl implementation (https://github.com/iotaledger/ccurl) that the official wallet uses, so it should be just as safe as the wallet. But since iotalk does not require a balance, there is no need to use a seed that has a balance.

**The roadmap includes plans to allow users to send IOTAs to contacts in the app. Sending messages will always be free.**

***

### How does iotalk work?

When you create an account in iotalk, there is an NTRU public/private key pair created on the the machine that you are using. NTRU is generally considered to be a quantum-resistant encryption technology. Both keys are stored in an encrypted file on that machine. The seed that you used to log in to iotalk is the encryption key for the file, so the private key is only usable by the owner of that seed. The public key is then published on the Tangle as a transaction bundle. The public key is hashed using the ccurl function to come up with a Tangle address. This way the address itself serves as a fingerprint or checksum of the public key. Only one valid public key can ever be published at any given Tangle address. The public key transactions are also tagged with the first 27 trytes of the address. This 27 tryte tag is the part of your iotalk account address after the "@" character and is how other iotalk users can find your key in order to send messages to you. 

After establishing a connection between 2 users, iotalk uses the public keys to send an encrypted message to the public key owner that includes a MAM key. From that point on, iotalk uses standard MAM protocol to send and receive messages. So essentially the NTRU public keys serve to 1) act as a unique identifier to start sending messages to, similar to an email address, and 2) encrypt the initial MAM keys that are used for sending messages.


***

### How can I see the transactions that iotalk creates?

Creating an account in iotalk creates a transaction bundle that holds the account public key. This bundle can be found by searching Tangle transaction tags for the 27 character string that is to the right of the "@" character in the account address. One online tool for this is https://thetangle.org

All message between users use MAM, which creates a new address for each message sent. This address is stored as metadata in iotalk but is not currently available for users to access. A future enhancement to allow users to view this information is on the roadmap.  

***

### Can I access my messages from another machine?

This is possible but complicated. All account, contact and message data is stored in encrypted files on the machine where you have iotalk installed. If you copied those files file to another machine that had also iotalk installed, you could then login on that other machine and see your account, contacts and messages.

More information about user data is at https://github.com/xx10t4/iotalk/wiki/User-data

**The roadmap includes plans to allow users to easily sync their accounts across multiple machines.**