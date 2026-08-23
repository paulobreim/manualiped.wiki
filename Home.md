# Explicação das Tasks do IPED

## **DIETask**
**Função:** Identifica arquivos executáveis e possíveis ameaças, baseado em "Detect It Easy".  
**Como Funciona:** Analisa tipo de executável, packers, compiladores e sinais de malware.  
**Interpretação:** Relevante em análise de malware e investigação técnica avançada.  
**Tempo alto:** Muitos executáveis.

---

## **SignatureTask**
**Função:** Identifica o tipo real do arquivo.  
**Como Funciona:** Analisa a assinatura binária (*magic numbers*) e ignora a extensão do arquivo.  
**Interpretação:** Essencial para detectar arquivos ocultos e arquivos com extensão renomeada de forma maliciosa.  
**Tempo alto:** Muitos arquivos desconhecidos ou com tipos variados.


# Pesquisas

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