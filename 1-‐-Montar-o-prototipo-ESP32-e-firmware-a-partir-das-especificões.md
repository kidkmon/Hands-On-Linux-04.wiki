
**Protótipo smartlamp **

 Composto por:
*  Microcontrolador ESP WROOM-32;
*  LDR (LIGHT DEPENDENT RESISTOR), trata-se de um compomente eletrônico que varia a resistência de acordo com a luz incide sobre ele;
*  LED diodo emissor de luz;
*  Resistor de 10kOhms.
![](https://content.instructables.com/FOL/YWLI/JEOILQ5U/FOLYWLIJEOILQ5U.png?auto=webp&fit=bounds&frame=1&width=1024)


A primeira montagem da placa os componentes estavam todos em série, dessa forma, condicionando o LED está sempre em 3,3Vdc e os comandos não estavam sendo mostrados no console do arduino.
Detectado esta falha alteramos o circuito adicionando mais um resistor e o LED foi para uma entrada analógica.

Abaixo a nossa primeira montagem:
<p align="center">
<img src="https://i.imgur.com/qBmExMd.jpeg" width="800">
</p>
Segunda montagem:
<br>
<br>
<br>
<p align="center">
<img src="https://i.imgur.com/i9RurPi.jpeg" width="800" margin="center">
</p>
Como podemos ver na imagem da segunda montagem, foi feita as seguintes conexões:
<br>
O anodo do led foi conectado a entrada GPIO25 do Esp32;
<br>
Uma ponta do resistor 1 de 10kOhm em série com o catodo do led;
<br>
A outra ponta do resistor 1 conectado ao GND do Esp32;
<br>
Uma ponta do LDR conectado ao 3V3 do Esp32;
<br>
A outra ponta do LDR conectado no GPIO34 do Esp32;
<br>
Uma ponta do resistor 2 de 10kOhm em paralelo com uma ponta do LDR (A mesma conectada ao GPIO34);
<br>
A outra ponta do resistor 2 conectado ao GND do Esp32.
 


Após a montagem do circuito do smartlap próximo passo deve ser firmware deve ser programado no Arduino IDE. O firmware deve se comunicar pela porta serial do computador.
<br>
O código do smartlamp.ino foi ajustado para funcionar corretamente no Arduino:
[Código do smartlamp.ino](https://github.com/kidkmon/Hands-On-Linux-04/blob/main/smartlamp.ino)
<br>
Primeiramente, foi necessário realizar a conexão da porta serial com o computador e verificar se estava reconhecendo o Esp32 (lsusb);
<br>
No código ajustado, foi atendido os itens solicitados:
<br>
* SET_LED X
* GET_LED
* GET_LDR
<br>
Imagem com a saída dos comandos:
<br>
<br>

<p align="center">
<img src="https://i.imgur.com/Wdfeoev.png" width="800">
</p>

Imagem com SET_LED = 10:
<br>
<p align="center">
<img src="https://i.imgur.com/qpFYohj.jpeg" width="800">
</p>

Imagem com SET_LED = 100:
<br>
<p align="center">
<img src="https://i.imgur.com/4MHnmCm.jpeg" width="800">
</p>

Imagem com GET_LDR baixo, sem luz próxima:
<br>
<p align="center">
<img src="https://i.imgur.com/XXR0hYz.jpeg" width="800">
</p>

Imagem com GET_LDR alto, com luz próxima:
<br>
<p align="center">
<img src="https://i.imgur.com/rE5HUEC.jpeg" width="800">
</p>

Valores das imagens de GET_LDR com valor baixo (sem luz) e GET_LDR com valor alto (com luz), respectivamente:
<br>
<p align="center">
<img src="https://i.imgur.com/57JhaNr.png" width="800">
</p>

 * Alexandre Bruno: Responsável por auxiliar na conexão do firmware com o Arduino IDE, e junto com a equipe, notar a falta de informações no código e valores.

* Matheus Fernandes: Responsável por montar Hardware, ajustes na documentação, realizar ajustes no firmware e arrumar o código do smartlamp.ino.

* Helen Reis: Responsável por montar o Hardware, fazer a documentação da montagem e execução, ajustes no firmware e smartlamp.ino.

| Aluno(a) | Principais Contribuições |
| :--- | :--- |
| **[Matheus Fernandes]** | Responsável por montar Hardware, fazer as conexões, ajustes na documentação, realizar ajustes no firmware e arrumar o código do smartlamp.ino. |
| **[Helen Reis]** | Responsável por montar o Hardware, fazer a documentação da montagem e execução, ajustes no firmware e smartlamp.ino.
| **[Alexandre Bruno]** | Responsável por auxiliar na conexão do firmware com o Arduino IDE, e junto com a equipe, notar a falta de informações no código e valores.|

