All user data - accounts, contacts, messages, and configuration - is stored in encrypted files on your computer. The files are encrypted using the seed that you logged in with. 

The location of the files varies depending on your operating system:

* **Windows:** C:\Users\\\<you>\AppData\Roaming\iotalk
* **Linux:** ~/.config/iotalk
* **Mac OS:** ~/Library/Application Support/iotalk

For each seed that anyone has used to login to iotalk on your computer, there will be 4 files with an 81-character name. For example:

* ASQNTCWLHVOQOQENKD9IGHRTULSJAEYUBWMQSNBTABNQJONOIFYJUKNPLEOYV9FFOFUFHTXNGDXMCXTJCLCCEGOIJZ.accounts.1.data
* ASQNTCWLHVOQOQENKD9IGHRTULSJAEYUBWMQSNBTABNQJONOIFYJUKNPLEOYV9FFOFUFHTXNGDXMCXTJCLCCEGOIJZ.config.1.data
* ASQNTCWLHVOQOQENKD9IGHRTULSJAEYUBWMQSNBTABNQJONOIFYJUKNPLEOYV9FFOFUFHTXNGDXMCXTJCLCCEGOIJZ.contacts.1.data
* ASQNTCWLHVOQOQENKD9IGHRTULSJAEYUBWMQSNBTABNQJONOIFYJUKNPLEOYV9FFOFUFHTXNGDXMCXTJCLCCEGOIJZ.messages.1.data

These files are encrypted using the seed that you logged in to iotalk with. They can be copied to another computer that has iotalk installed and then all of your data will be accessible on both computers, though it will get out of sync as son as you send a message from one of the machines. 

The roadmap includes giving users the ability to more easily sync data across multiple devices.

**Important Note 1:** the **names** of these files must stay exactly the same when you copy them to the second computer.

**Important Note 2:** deleting the _accounts.data_ file will make all of the accounts that are tied to that seed completely inaccessible, forever. You can of course always generate a new account using the same seed, but message from the previous account will not be accessible.

**Important Note 3:** deleting the _messages.data_ file will make all of the previous messages you sent to any contacts completely inaccessible, forever. Messages _to_ you will still be accessible - they will appear as 'new' messages the next time you login to iotalk on that computer, assuming you have NOT deleted the _accounts.data_ and _contacts.data_ files.


