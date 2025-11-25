## Linux mint

**sites**
---
Guia Foca: https://guiafoca.org/

SS64: https://ss64.com/

Aurelio: https://aurelio.net/

DistroWatch: https://distrowatch.com/

https://linuxmint.com/

https://w3techs.com/


<img width="1440" height="900" alt="Captura de tela de 2025-11-07 15-04-52" src="https://github.com/user-attachments/assets/6d0f0a17-21c9-4ab0-ae12-1d3bdf237847" />


---
Instalação personalizado do Windows 11 para PCs que não tem os recursos obrigatórios:
Após a escolha da versão do Windows, se aparecer a mensagem que não é possível instalar, voltar para a tela de escolha da versão e pressionar <shift> <F10> para abrir o prompt de comando.

Digitar: regedit

No registro do Windows, expandir:
HKey_Local_Machine
System
Setup
*** Selecionar o Setup com botão direito do mouse e criar uma chave de nome: LabConfig

No lado direito (em branco) criar 4 Valor DWORD (32bits)

ByPassTPMCheck
ByPassSecureBootCheck
ByPassRAMCheck
ByPassStorageCheck
ByPassCPUCheck

Modificar os valores hexadecimal para 1

Fechar o registro do Windows e prosseguir

____________________________________________
Instalação do Windows sem internet

<shift><F10>
digitar: oobe\bypassnro





