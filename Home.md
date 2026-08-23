===IPED Tasks===
*SkipCommitedTask
**Função
aaaa
# Search Tips<br><br>
### 1. Different ways to search e-mails.<br>
In the search field type:<br><br>
**All messages from one user to another**<br>
Communication\\\:From:"user1@domain1.com" AND Message\\\-Recipient\\\-Address:"user2@domain2.com"<br>
In the **Message\\\-Recipient\\\-Address** field, IPED-SearchApp will search in the fields TO, CC and BCC.<br><br>

**Messages from user A to user B, and vice versa**<br>You can use OR logical<br>
(Communication\\\:From:"user1@domain1.com" AND Message-Recipient-Address\\\:"user2@domain2.com") OR (Communication\\\:From:"user2@domain2.com" AND Message-Recipient-Address\\\:"user1@domain1.com")<br><br>

**Messages from user A to all users from a domain**<br>
You can also use the search properties with \*, like this:<br>
Communication\\\:From:"user1@domain1.com" AND Message\\\-Recipient\-Address:"*@domain2.com"<br><br>

**Messages to an user**<br>
Message\\\-Recipient\\\-Address:"user2@domain2.com"<br><br>


**Messages communication between two dates**<br>
Communication\\\:Date:[2023-09-11 TO 2023-09-31T12\\\:59\\\:59Z]

**Messages communication in a specific date**<br>
Communication\\\:Date:[2023-06-23 TO 2023-06-23T12\\\:59\\\:59Z]