1) No Mac OSX caso você tenha o erro
<a target="_blank" href="http://stackoverflow.com/questions/19542427/java-applet-cant-open-files-under-safari-7-mac-os-x-10-9">java.io.FileNotFoundException: * (Operation not permitted)</a>

2) Em qualquer ambiente o erro:
_Caused by: java.security.InvalidKeyException: Illegal key size or default parameters_**
Significa que você não instalou as bibliotecas de criptografia forte no seu JDK.

<a target="_blank" href="http://www.oracle.com/technetwork/java/javase/downloads/jce-6-download-429243.html">Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files 6</a>

<a target="_blank" href="http://www.oracle.com/technetwork/java/javase/downloads/jce-7-download-432124.html">Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files 7</a>

<a target="_blank" href="http://www.oracle.com/technetwork/java/javase/downloads/jce8-download-2133166.html">Java Cryptography Extension (JCE) Unlimited Strength Jurisdiction Policy Files 8</a>

3) Como habilitar o Applet Java no Chrome: http://www.adminarsenal.com/admin-arsenal-blog/powershell-enabling-disabling-google-chrome-plugins-using-the-registry

4) O apple CAPI depende do <a target="_blank" href="https://www.microsoft.com/en-us/download/details.aspx?id=30679">Visual C++ redistributal instalado na maquina</a>
