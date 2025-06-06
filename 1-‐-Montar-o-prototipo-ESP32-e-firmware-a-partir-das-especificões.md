
**Protótipo smartlamp **

 Composto por:
*  Microcontrolador ESP WROOM-32;
*  LDR (LIGHT DEPENDENT RESISTOR), trata-se de um compomente eletrônico que varia a resistência de acordo com a luz incide sobre ele;
*  LED diodo emissor de luz;
*  Resistor de 10kOhms.
![](https://content.instructables.com/FOL/YWLI/JEOILQ5U/FOLYWLIJEOILQ5U.png?auto=webp&fit=bounds&frame=1&width=1024)






A primeira montagem da placa os componentes estavam todos em série, dessa forma, condicionando o LED está sempre em 3,3Vdc e os comandos não estavam sendo mostrados no console do arduino.
 







Após a montagem do circuito do smartlap próximo passo deve ser firmware deve ser programado no Arduino IDE Use como base o arquivo.
O firmware deve se comunicar pela porta serial do computador e responder os seguintes.








 * Alexandre Bruno: Responsável por auxiliar na conexão do firmware com o Arduino IDE, e junto com a equipe a mexer no código, e notar a falta de informações no código e valores.

* Matheus Fernandes: Responsável por montar Hardware, fazer um protótipo online do circuito, realizar ajustes no firmware e no código do smartlamp.ino

* Helen Reis: Responsável por montar o Hardware, fazer a documentação, e ajustes no firmware.

* VENDOR_ID e PRODUCT_ID indefinidos – Você deve substituir SUBSTITUA_PELO_VENDORID e SUBSTITUA_PELO_PRODUCTID por valores reais : 0x10C4, 0xEA60 para o CP2102).

* Constantes como BUFFER, ? não definidas na chamada usb_bulk_msg.

* VENDOR_ID e PRODUCT_ID indefinidos – Você deve substituir SUBSTITUA_PELO_VENDORID e SUBSTITUA_PELO_PRODUCTID por valores reais : 0x10C4, 0xEA60 para o CP2102).************```