All user data - accounts, contacts, messages, and configuration - is stored in encrypted files on your computer. The files are encrypted using the seed that you logged in with. 

The location of the files varies depending on your operating system:

* **Windows:** C:\Users\\\<you>\AppData\Roaming\iotalk
* **Linux:** ~/.config/iotalk
* **Mac OS:** ~/Library/Application Support/iotalk

For each seed that anyone has used to login to iota1k on your computer, there will be 4 files with an 81-character name. For example:

* ASQNTCWLHVOQOQENKD9IGHRTULSJAEYUBWMQSNBTABNQJONOIFYJUKNPLEOYV9FFOFUFHTXNGDXMCXTJCLCCEGOIJZ.accounts.data
* ASQNTCWLHVOQOQENKD9IGHRTULSJAEYUBWMQSNBTABNQJONOIFYJUKNPLEOYV9FFOFUFHTXNGDXMCXTJCLCCEGOIJZ.config.data
* ASQNTCWLHVOQOQENKD9IGHRTULSJAEYUBWMQSNBTABNQJONOIFYJUKNPLEOYV9FFOFUFHTXNGDXMCXTJCLCCEGOIJZ.contacts.data
* ASQNTCWLHVOQOQENKD9IGHRTULSJAEYUBWMQSNBTABNQJONOIFYJUKNPLEOYV9FFOFUFHTXNGDXMCXTJCLCCEGOIJZ.messages.data

These files are encrypted using the seed that you logged in to iota1k with. They can be copied to another computer that has iota1k installed and then all of your data will be accessible on both computers. 

**Important Note 1:** the **names** of these files must stay exactly the same when you copy them to the second computer.

**Important Note 2:** deleting the _accounts.data_ file will make all of the accounts that are tied to that seed completely inaccessible, forever.

**Important Note 3:** deleting the _messages.data_ file will make all of the previous messages you sent to any contacts completely inaccessible, forever. Messages _to_ you will still be accessible - they will appear as 'new' messages the next time you login to iota1k on that computer, assuming you have NOT deleted the _accounts.data_ and _contacts.data_ 


