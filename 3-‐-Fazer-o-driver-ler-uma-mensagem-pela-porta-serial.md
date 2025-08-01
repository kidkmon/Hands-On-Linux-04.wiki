### **Implementação**

O objetivo é realizar os ajustes no arquivo `serial.c` e completar as funções para ler a resposta enviada pelo firmware do SmartLamp através da comunicação USB, extrair o valor numérico do sensor LDR e atualizar a variável global `LDR_value`.

A implementação foi realizada seguindo os seguintes passos:

1.  **Função de Leitura:** A função `usb_bulk_msg` foi utilizada para realizar a leitura dos dados enviados pelo dispositivo. Ela foi configurada para ler do *endpoint* de entrada (`usb_in`), armazenando os dados recebidos no buffer `usb_in_buffer` e a quantidade de bytes lidos na variável `actual_size`.

    ```c
    ret = usb_bulk_msg(smartlamp_device, usb_rcvbulkpipe(smartlamp_device, usb_in), usb_in_buffer, usb_max_size - 1, &actual_size, 1000);
    ```

2.  **Tratamento do Buffer como String:** Como foi explicado durante o Hands On, o dado recebido pela `usb_bulk_msg` é um fluxo de bytes brutos, não uma string normal. Para que pudéssemos utilizar funções de manipulação de string, foi crucial adicionar um caractere nulo (`\0`) ao final dos dados recebidos. Isso sinaliza o fim da string, evitando que funções como `sscanf` leiam lixo de memória.

    ```c
    usb_in_buffer[actual_size] = '\0';
    ```

3.  **Extração do Valor Numérico:** A função `sscanf` serve para analisar o conteúdo. Foi utilizado o formato `"RES GET_LDR %d"`, seguindo o padrão do .ino e implementação das tasks anteriores, que busca pela string exata "RES GET\_LDR " e extrai o valor inteiro (`%d`) que tem depois dela. O valor extraído é armazenado em uma variável local `val`.

    ```c
    if (sscanf(usb_in_buffer, "RES GET_LDR %d", &val) == 1) {
        return val;
    }
    ```

    O `sscanf` retorna o número de itens que conseguiu ler e atribuir com sucesso. Ao verificar se o retorno é `1`, garantimos que o valor do LDR foi extraído corretamente.

4.  **Comunicação:** Para lidar com possíveis falhas de comunicação ou *timing*, a lógica de leitura foi encapsulada em um laço `while` que permite até 5 tentativas. Se a leitura e a extração do valor forem bem-sucedidas, a função retorna o valor imediatamente. Caso todas as tentativas falhem, a função retorna `-1`, indicando um erro.

Ao final, na função `usb_probe`, o valor retornado por `usb_read_serial()` é atribuído à variável global `LDR_value`, cumprindo o objetivo final da tarefa.

### **Dificuldades**

* Entendimento de como a leitura do buffer funciona.
* Nem todas as vezes o valor do buffer irá conseguir ler na primeira tentativa, pois podem existir certos ruídos durante o processo de comunicação com o driver, esses ruídos precisam ser tratados.
* Converter o buffer em um array.
* Filtrar o valor do array e retornar o valor na função `usb_read_serial`.
* Fazer com o que o driver se comunicasse de forma que conseguissimos extrair os valores, problemas de comunicação.
* Sincronização, já que a comunicação USB não é instantânea. Após enviar o comando "GET\_LDR", era preciso garantir que o driver não tentasse ler a resposta antes que o firmware do SmartLamp tivesse tempo de processar o comando e enviá-la. A solução inicial com `msleep()` ajudou, mas a adição de um laço de tentativas (`retries`) na função de leitura tornou o driver mais resiliente a variações no tempo de resposta do dispositivo.

### **Alunos Responsáveis e Contribuições**

| Aluno(a) | Principais Contribuições |
| :--- | :--- |
| **[Matheus Fernandes]** | Ideação e código escrito. Documentação. Implementação do smart.ino. Implementação da função `usb_read_serial`, utilizando `usb_bulk_msg` para a leitura e `sscanf` para a extração do valor numérico. Laço de `retries` na função de leitura. Implementação da Função para enviar o comando de ativação para a UART do CP210x (activate_cp210x_uart) |
| **[Kid Mendes]** | Ideação e código escrito, tratamento de leitura do buffer. |
| **[Arthur Douglas** | Ideação e código escrito, ajustes no smartlamp.ino |
| **[Tarcisio Marinho]** |Ideação e código escrito. |
