# Documentação de comandos para gerar imagem para RPI3 (Yocto)

**Criar pasta para geração dos componentes**

`
$ cd
$ mkdir -p $HOME/workspace/yocto_rpi3
$ cd $HOME/workspace/yocto_rpi3
`

**Instalação de dependências**

`
$ sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat libsdl1.2-dev xterm
` 

**Clonando o repositório do Yocto**

`
$ git clone git://git.yoctoproject.org/poky
$ cd poky
`

**Indo para o branch do ultimo release (20/03/2018)**

`
$ git checkout rocko
$ cd ..
`

**Adicionando o Layer para a placa Raspberry PI 3**

`
$ git clone git://git.yoctoproject.org/meta-raspberrypi
`

**Entrando na pasta meta-raspberrypi para selecionar branch do release do yocto**

`
$ cd meta-raspberrypi
$ git checkout rocko
$ cd ..
`

**Clonando dependencia da BSP das raspberry pi (Descrito no readme)**

`
$ git clone git://git.openembedded.org/meta-openembedded
`

**Entrar na pasta meta-openembedded para selecionar o branch correto do release do yocto**

`
$ cd meta-openembedded
$ git checkout rocko
$ cd ..
`

**Iniciar o ambiente de desenvolvimento**

`
$ source oe-init-build-env ../build-rpi
`

**Após realizar o "$ source...", modificar o arquivo ".conf/bblayers.conf" para adicionar os layers necessários. A variável BBLAYERS deve ficar da seguinte forma:**

BBLAYERS ?= " \
  $(HOME)/workspace/yocto_rpi3/poky/meta \
  $(HOME)/workspace/yocto_rpi3/poky/meta-poky \
  $(HOME)/workspace/yocto_rpi3/poky/meta-yocto-bsp \
  $(HOME)/workspace/yocto_rpi3/poky/meta-openembedded\meta-oe \
  $(HOME)/workspace/yocto_rpi3/poky/meta-openembedded\meta-multimedia \
  $(HOME)/workspace/yocto_rpi3/poky/meta-openembedded\meta-networking \
  $(HOME)/workspace/yocto_rpi3/poky/meta-openembedded\meta-python \
  $(HOME)/workspace/yocto_rpi3/poky/meta-raspberrypi \
  "

**Com a modificação acima, iremos modificar o arquivo ".conf/local.conf" para selecionar a máquina adequada. Alterar a variável MACHINE para "raspberrypi3". Lista de machines disponíveis no arquivo README.**

MACHINE ??= "raspberrypi3"

**Opcional: Definir pasta de cache, downloads para poupar espaço de disco**

**Definição da pasta de Downloads.**
DL_DIR = "/media/bmendonca/dev_drive/yocto_tmp_dir/downloads"

**Definição da pasta de cache para compilação.**
SSTATE_DIR = "/media/bmendonca/dev_drive/yocto_tmp_dir/sstate-cache"

**Definição da pasta para os arquivos temporários.**
TMPDIR = "/media/bmendonca/dev_drive/yocto_tmp_dir/tmp"

**Com as modificações acima efetuadas, podemos realizar o teste de compilação.**

`
$ bitbake rpi-hwup-image
`

**Se a compilação for bem sucedida, podemos começar a adicionar o QT para compilação na imagem. Primeiro iremos realizar o clone do repositório:**

`
$ cd ../poky
$ git clone git://github.com/meta-qt5/meta-qt5.git
`

**Seleção do branch de desenvolvimento correto para a aplicação:**

`
$ cd meta-qtt
$ git checkout rocko
$ cd ..
`

**Modificar o arquivo ".conf/bblayers.conf" para adicionar o layer do meta-qt. A variável BBLAYERS deve ficar da seguinte forma:**

BBLAYERS ?= " \
  $(HOME)/workspace/yocto_rpi3/poky/meta \
  $(HOME)/workspace/yocto_rpi3/poky/meta-poky \
  $(HOME)/workspace/yocto_rpi3/poky/meta-yocto-bsp \
  $(HOME)/workspace/yocto_rpi3/poky/meta-openembedded/meta-oe \
  $(HOME)/workspace/yocto_rpi3/poky/meta-openembedded/meta-python \
  $(HOME)/workspace/yocto_rpi3/poky/meta-openembedded/meta-multimedia \
  $(HOME)/workspace/yocto_rpi3/poky/meta-openembedded/meta-networking \
  $(HOME)/workspace/yocto_rpi3/poky/meta-raspberrypi \
  $(HOME)/workspace/yocto_rpi3/poky/meta-qt \
  "




