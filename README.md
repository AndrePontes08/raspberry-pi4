## **Como Ativar um Display LCD de 3.5" via GPIO no UmbrelOS**

### **Introdução**

Muitos displays LCD de 3.5 polegadas que se conectam diretamente aos pinos GPIO do Raspberry Pi não funcionam "de fábrica" com o UmbrelOS. Isso ocorre porque o UmbrelOS é um sistema minimalista, focado em ser um servidor, e não inclui os drivers de hardware para esses displays. Além disso, por segurança, ele protege a partição de inicialização (`/boot`) contra modificações.

Este guia mostrará como instalar manualmente os drivers necessários e configurar o UmbrelOS para usar o seu display.

### **Pré-requisitos**

  * Um Raspberry Pi com UmbrelOS já instalado e funcionando.
  * O display LCD de 3.5 polegadas devidamente conectado aos pinos GPIO.
  * Um computador na mesma rede do seu Raspberry Pi para acesso via terminal (SSH).
  * Saber o endereço IP do seu Umbrel. (Você pode encontrá-lo na lista de dispositivos do seu roteador).

-----

### **Passo a Passo**

#### **Passo 1: Conectar ao Umbrel via SSH**

Primeiro, precisamos acessar o terminal do seu UmbrelOS a partir de outro computador.

1.  Abra um terminal no seu computador:

      * **Windows:** Use o PowerShell ou o Prompt de Comando.
      * **macOS/Linux:** Use o aplicativo Terminal.

2.  Digite o comando abaixo, substituindo `IP_DO_SEU_PI` pelo endereço IP real do seu dispositivo:

    ```bash
    ssh umbrel@IP_DO_SEU_PI
    ```

3.  Será solicitada uma senha. Digite a senha que você usa para acessar a interface web do seu Umbrel.
    *(Observação: a senha padrão original do Umbrel é `moneyprintergobrrr`)*.

#### **Passo 2: Baixar os Scripts de Instalação do Driver**

Agora, vamos baixar um pacote de drivers comum para esses displays, diretamente do GitHub.

1.  Execute o seguinte comando para clonar (baixar) o repositório:

    ```bash
    git clone https://github.com/goodtft/LCD-show.git
    ```

2.  Após o download, entre na pasta que foi criada:

    ```bash
    cd LCD-show
    ```

#### **Passo 3: Habilitar a Escrita na Partição de Boot**

Este é o passo mais crucial. O UmbrelOS monta a partição `/boot` como "somente leitura" para protegê-la. Precisamos desativar temporariamente essa proteção para que o script de instalação possa copiar os drivers e modificar o arquivo de configuração.

1.  Execute o comando abaixo para remontar a partição no modo de leitura e escrita:
    ```bash
    sudo mount -o remount,rw /boot
    ```
    *Será solicitada a sua senha novamente.*

#### **Passo 4: Executar o Script de Instalação Correto**

Dentro da pasta `LCD-show` existem vários scripts, um para cada tipo de display. Para o seu modelo, o que funcionou foi o `LCD35-show`.

1.  Execute o script com permissões de superusuário (sudo):

    ```bash
    sudo ./LCD35-show
    ```

2.  **Opcional - Se o script acima não funcionar:** Se, após a reinicialização, a tela continuar branca, repita o **Passo 3** e depois execute este script alternativo, que é para outro controlador comum:

    ```bash
    sudo ./MHS35-show
    ```

### **O Que Esperar Durante a Instalação**

  * O terminal mostrará muito texto, instalando pacotes e compilando código.
  * **É NORMAL** ver erros no final relacionados a pacotes como `xserver-xorg-input-evdev`. Isso acontece porque o script tenta instalar componentes de interface gráfica de desktop que o UmbrelOS não possui. **Ignore esses erros.**
  * Ao final do processo, **o script irá reiniciar o seu Raspberry Pi automaticamente**. Sua conexão SSH será encerrada.

### **Conclusão e Verificação**

Após o Raspberry Pi reiniciar (lembre-se de fazer isso **sem nenhum cabo HDMI conectado**), o seu display LCD de 3.5 polegadas deverá ligar e exibir o terminal de texto de inicialização do UmbrelOS.

Parabéns! Seu display agora está configurado e funcionando, permitindo que você monitore seu Umbrel sem a necessidade de um monitor externo.
