Descreva o funcionamento da função usb_bulk_msg

int usb_bulk_msg (struct usb_device * usb_dev, unsigned int pipe, void * data, int len, int * actual_length, int timeout);

* usb_dev: ponteiro para dispositivo USB para o qual a mensagem será enviada;
* pipe: endpoint pipe para a qual a mensagem será enviada;
* data:ponteiro para os dados a serem enviados;
* len: comprimento em bytes dos dados a serem enviados;
* actual_length: ponteiro para um local onde armazenar o comprimento real transferido em bytes;
* timeout:tempo em milissegundos (ms) a aguardar pela conclusão da mensagem antes de expirar (se 0, a espera é infinita).