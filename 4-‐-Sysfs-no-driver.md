
### **O que é o sysfs:**

O sysfs é um sistema de arquivos virtual do Linux. Ele exporta informações sobre os dispositivos e drivers do sistema para o userspace através de uma estrutura de diretórios e arquivos simples. Com isso é possivel usar comandos de arquivo padrão, como cat para ler e echo para escrever, que vai ser utilizado nessa atividade, em vez de chamadas de sistema complexas.

### **Sobre o kobj_attribute**

O struct kobj_attribute é a estrutura usada para definir um arquivo dentro de um diretório no sysfs. Ela conecta as propriedades de um arquivo com as funções do driver que serão chamadas quando o arquivo for lido ou escrito.

Para criar o arquivo /sys/kernel/smartlamp/led, foi usado uma kobj_attribute com quatro componentes principais:

* Nome (.attr.name): Definido como "led". É o nome do arquivo que aparece no diretório do sysfs e que o usuário vai interagir.

* Modo (.attr.mode): Definido como 0664. Define as permissões do arquivo, permitindo que o root e membros do mesmo grupo possam ler e escrever, enquanto outros usuários podem apenas ler.

* Função led_show: É a função chamada quando o arquivo é lido (cat). Ela envia o comando GET_LED ao dispositivo, lê a resposta, extrai o valor numérico da luminosidade e o retorna como texto para o usuário.

* Função store (led_store): É a função chamada quando se escreve no arquivo (echo). Ela converte o texto enviado pelo usuário em um número, envia o comando SET_LED correspondente para o dispositivo para alterar a luminosidade e consome a resposta de confirmação.

### **Alunos Responsáveis e Contribuições**

| Aluno(a) | Principais Contribuições |
| :--- | :--- |
| **[Matheus Fernandes]** | Implementação da função led_show e a lógica de comunicação para obter o valor do dispositivo, estruturação  a criação do kobject e do grupo de atributos no probe e todo o resto, e documentação |
