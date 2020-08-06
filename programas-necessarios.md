## Instalação de Programas Necessários para o Angular

##### Instalando Node.js

* Node.js é o primeiro programa que precisamos instalar para utilizar o Angular
* O Node.js é uma plataforma JavaScript para programação de fins gerais que permite que os usuários construam aplicativos de rede rapidamente. Ao potencializar o JavaScript em ambos front e backend, o Node.js torna o desenvolvimento mais consistente e integrado.
* Iremos instalar o Node.js com NVM.

###### Instalando NVM

* **NVM** significa **N**ode **V**ersion **M**anager
* Ficar gerenciando várias versões de algo pode ser chato, mas o NVM deixa tudo bem simples. É um dos gerenciadores de versão de Node.js mais utilizados. 
* Com o NVM a gente pode ver as versões do Node, escolher quais queremos instalar ou desisntalar e definir qual queremos usar em cada momento ou projeto.
  

A versão Atual do NVM é `0.35.3` mas se pode verificar a versão atual no [Github Oficial](https://github.com/nvm-sh/nvm#installing-and-updating)

Para baixar e instalar, utilize o seguinte comando completo no seu terminal Linux, Verifique se você possui o **curl** instalado:

```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.35.3/install.sh | bash
```
O NVM  vai ser instalado e vai criar o Diretório `~/curl`

Após instalado, feche o terminal e abra um novo e teste para ver se foi instalado

```shell
command -v nvm
```

* Para verificar as versões de Node possiveis, utilize o comando: `nvm ls-remote`

* Para baixar uma versão de Node, utilize o comando: `nvm install version` onde _version_ é o numero da versão

No meu caso o Node é a versão `12.18.3`

```shell
> command -v nvm
nvm
> nvm install 12.18.3
...
```

<img src="images/programas/nvm-install.png">

### Instalando NPM

* Após ter baixado o Node, precisamos do programa **NPM**
* **NPM** é um Gerenciador de Pacotes do Node, ele normalmente vem junto quando instalamos o Node em nossos computadores

Para instalar caso não tenha, usamos o comando `sudo apt-get install npm`

Para vermos se está instalado usamos `npm -v`

Para baixar um Pacote usamos o comando `sudo nvm install packageName` sendo que _packageName_ é o nome do Pacote que queremos

**NPM** é principalmente usado em um Diretório especifico de trabalho, portanto se quisermos instalar algo em nosso computador, devemos usar a tag `-g` para instalar o programa globalmente


 




