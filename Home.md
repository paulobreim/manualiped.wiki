# Search Tips<br><br>
### 1. Search for e-mail messages sent from one user to another.
In the search field type:<br>
Communication\:From:"user1@domain1.com" AND Message\-Recipient\-Address:"user2@domain2.com"<br>
**Message\-Recipient\-Address** will search the TO, CC, and BCC fields.<br><br>
If you need to search in both directions, i.e. messages from user A to user B, and vice versa, you can use logical OR, like this:<br>
(Communication:From:"user1@domain1.com" AND Message-Recipient-Address:"user2@domain2.com") OR (Communication:From:"user2@domain2.com" AND Message-Recipient-Address:"user1@domain1.com")<br><br>
You can also use the search properties with \*, like this:<br>
Communication\:From:"user1@domain1.com" AND Message\-Recipient\-Address:"*@domain2.com"<br><br>
