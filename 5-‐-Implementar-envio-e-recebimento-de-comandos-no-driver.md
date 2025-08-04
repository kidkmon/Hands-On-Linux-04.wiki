Essa função envia uma quantidade de mensagens para um específico endpoint e aguarda até a mensagem ser enviada. Caso ocorra tudo bem a função retorna 0, caso contrário, retorna um numero negativo. 

int usb_bulk_msg (struct usb_device * usb_dev, unsigned int pipe, void * data, int len, int * actual_length, int timeout);

* usb_dev: ponteiro para dispositivo USB para o qual a mensagem será enviada;
* pipe: endpoint pipe para a qual a mensagem será enviada;
* data:ponteiro para os dados a serem enviados;
* len: comprimento em bytes dos dados a serem enviados;
* actual_length: ponteiro para um local onde armazenar o comprimento real transferido em bytes;
* timeout:tempo em milissegundos (ms) de conclusão para o envio da mensagem antes de expirar.

[Documentação: usb_bulk_msg](https://manpages.debian.org/jessie-backports/linux-manual-4.8/usb_bulk_msg.9)


### **Alunos Responsáveis e Contribuições**

| Aluno(a) | Principais Contribuições |
| :--- | :--- |
| **[Helen Reis]** |Documentação. |
| **[xxx]** |  |