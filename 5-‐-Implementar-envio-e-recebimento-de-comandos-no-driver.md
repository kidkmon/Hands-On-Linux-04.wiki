### **Funcionamento da função usb_bulk_msg**

Essa função envia uma quantidade de mensagens para um específico endpoint e aguarda até a mensagem ser enviada. É a interface síncrona do kernel Linux para realizar transferências de dados do tipo "bulk" (em massa) com um dispositivo USB. Transferências bulk são projetadas para grandes quantidades de dados. Isso as torna ideais para comunicação serial, como no nosso caso.

A função é utilizada tanto para enviar (escrever) quanto para receber (ler) dados, e seu comportamento é definido por seus parâmetros:

`struct usb_device *dev`: Um ponteiro para o dispositivo USB com o qual queremos nos comunicar.

`unsigned int pipe`: Este parâmetro define a "direção" e o "endereço" da comunicação. Ele é gerado por macros auxiliares:

`usb_sndbulkpipe`(dev, endpoint): Cria um "pipe" de saída, para enviar dados do computador para o dispositivo.

`usb_rcvbulkpipe`(dev, endpoint): Cria um "pipe" de entrada, para receber dados do dispositivo para o computador.

void *data (`usb_out_buffer` e `usb_in_buffer`): Um ponteiro para o buffer. Na escrita, é o buffer que contém os dados a serem enviados. Na leitura, é o buffer onde os dados recebidos serão armazenados.

int len (strlen(command)): O tamanho (em bytes) dos dados a serem transferidos. Um parametro de entrada.

int *actual_length: Um ponteiro para uma variável inteira que, após a função retornar, conterá o número de bytes que foram realmente transferidos. Um parametro de recebimento.

int timeout: O tempo máximo de espera (em milissegundos) para que a operação seja concluída. Se a operação não for concluída nesse tempo, ela falha com um erro de timeout.

No nosso driver, usamos `usb_bulk_msg` duas vezes em cada transação: primeiro com `usb_sndbulkpipe` para enviar um comando (ex: "GET_LED\n") para o `usb_out_buffer`, e depois com `usb_rcvbulkpipe` para aguardar e receber a resposta do dispositivo no `usb_in_buffer`.

**Em resumo:**

int usb_bulk_msg (struct usb_device * usb_dev, unsigned int pipe, void * data, int len, int * actual_length, int timeout);

* usb_dev: ponteiro para dispositivo USB para o qual a mensagem será enviada;
* pipe: endpoint pipe para a qual a mensagem será enviada;
* data: ponteiro para os dados a serem enviados;
* len: comprimento em bytes dos dados a serem enviados;
* actual_length: ponteiro para um local onde armazenar o comprimento real transferido em bytes;
* timeout:tempo em milissegundos (ms) de conclusão para o envio da mensagem antes de expirar.

[Documentação: usb_bulk_msg](https://manpages.debian.org/jessie-backports/linux-manual-4.8/usb_bulk_msg.9)

**Vídeo do driver rodando:** [teste_de_comandos.mp4](https://drive.google.com/file/d/1PTL3fT9STTG9HP178KyLzP02OFhIPQRt/view?usp=drivesdk)


### **Alunos Responsáveis e Contribuições**

| Aluno(a) | Principais Contribuições |
| :--- | :--- |
| **[Matheus Fernandes]** | Implementação das demais funções sysfs , unificação criando a função principal, correção do erro em GET_TEMP e HUM, documentação da WIKI e do código. |
| **[Kid Mendes]** | Auxilio na implementação das outras funções sysfs, como TEMP E HUM e ajuda na correção de um erro no firmware do GET TEMP e HUM. Gravação do vídeo |
| **[Helen Reis]** | Documentação: resumo e referencia (manpages link). |