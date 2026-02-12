## 1. Acesso e Materiais Principais

### Autenticação no GitHub
- Faça login com sua conta **GitHub** no **Windows (Desktop SENAC)** e também no **Linux Mint**.

### Material das Aulas de GNU/Linux Desktop
[Repositório GitHub - vaamonde/dell-linuxmint](https://github.com/vaamonde/dell-linuxmint)

### Material da Rede SENAC-TAT
 `T:\Publica\!!!!!!!RobsonVaamonde\LinuxMint`

### Materiais Extras de Estudo
-  [Guia Foca](https://guiafoca.org/)
-  [SS64](https://ss64.com/)
-  [Aurelio](https://aurelio.net/)
-  [DistroWatch](https://distrowatch.com/)
-  [LPI Learning](https://learning.lpi.org/pt/)

---

##  2. Instalação e Configuração do Linux Mint

### Etapas Iniciais
1. **Copiar a ISO do Linux Mint 22.2** para o computador.  
2. **Criar a Máquina Virtual no VirtualBox**  
    [Guia de Instalação no VirtualBox 7.1](https://github.com/vaamonde/dell-linuxmint/blob/master/software/00-install-linuxmint-22.2-virtualbox-7.1.md)  
3. **Instalar o Linux Mint 22.2 (Zara)**  
4. **Atualizar o Sistema (MintUpdate)**  
5. **Instalar os Convidados do VirtualBox** (Guest Additions)

---

## 3. Conhecendo as Distribuições Linux

| Família | Exemplo | Gerenciador de Pacotes | Extensão |
|:---------|:----------|:--------------------------|:-----------|
| Debian (1993) | Ubuntu (2004), Linux Mint (2006) | apt-get / apt / dpkg | `.deb` |
| Red Hat (1995) | Fedora (2003) | dnf / yum / rpm | `.rpm` |

🔗 [Debian](https://www.debian.org/)  
🔗 [Ubuntu](https://ubuntu.com/)  
🔗 [Linux Mint](https://linuxmint.com/)

---

## 4. Instalação de Softwares no Linux Mint

### Navegadores Recomendados
- **Firefox (padrão):** [firefox.com/pt-BR](https://www.firefox.com/pt-BR/)  
- **Google Chrome:** [google.com/chrome](https://www.google.com/intl/pt-BR/chrome/)  
- **Chromium:** [chromium.org](https://www.chromium.org/getting-involved/download-chromium/)  
- **Microsoft Edge (Linux):** [microsoft.com/edge](https://www.microsoft.com/pt-br/edge/download?form=MA13FJ)  
- **Brave:** [brave.com/linux](https://brave.com/linux/)  
- **Vivaldi:** [vivaldi.com](https://vivaldi.com/pt-br/download/)  
- **Opera:** [opera.com](https://www.opera.com/pt-br)  
- **Falkon:** [flathub.org](https://flathub.org/en/apps/org.kde.falkon/install)  
- **Midori:** [astian.org/midori-browser](https://astian.org/midori-browser/linux/)

### Alternativas ao Microsoft Office
- **LibreOffice (padrão):** [libreoffice.org](https://www.libreoffice.org/download/download-libreoffice/)  
- **WPS Office:** [br.wps.com](https://br.wps.com/)  
- **FreeOffice:** [freeoffice.com](https://www.freeoffice.com/pt/)  
- **OnlyOffice Desktop:** [onlyoffice.com](https://www.onlyoffice.com/pt/desktop)

---

## 5. Terminal Linux (Bash/Shell)

### Teclas de Atalho
| Atalho | Função |
|:-------|:--------|
| Ctrl + Alt + T | Abrir Terminal |
| Ctrl + D | Fechar Terminal |
| Ctrl + Alt + Backspace | Finalizar ambiente gráfico |
| Ctrl + Alt + F1–F6 | Acessar terminais virtuais |
| Ctrl + Alt + F7 | Voltar ao ambiente gráfico |
| Ctrl + L | Limpar tela (clear) |
| TAB | Autocompletar comandos |
| Ctrl + Alt + L | Bloquear a tela |

---

## 6. Atualização e Limpeza do Sistema via Terminal

### Principais Comandos
```bash
sudo -i                           # modo administrador
sudo apt update                   # atualiza a lista de pacotes
sudo apt upgrade                  # atualiza os programas
sudo apt full-upgrade             # atualização completa
sudo apt dist-upgrade             # atualiza o kernel
sudo apt autoremove               # remove pacotes desnecessários
sudo apt autoclean                # limpa arquivos temporários
sudo apt clean && sudo apt update # limpa cache e atualiza
sudo reboot                       # reinicia o sistema
poweroff                          # desliga o sistema
```

### 7. Integração Git, VSCode e GitHub

## Instalação dos Programas (Linux Mint, Ubuntu, Winux)

```
sudo apt install git vim python3 pip notepadqq
```
## Instalação dos Programas (Manjaro)

```
sudo pacman -S git vim python python-pip notepadqq
```

## Comandos Git Essenciais - 1

```
git config --global user.name "coloque o seu nome com aspas"
```
```
git config --global user.email "o seu email, sem aspas(recomendo que coloque o mesmo email que usas no GitHUb)"
```
```
git config --global core.editor vim
```
```
git config --global merge.tool vimdiff
```
```
git config --global color.ui true
```

## Comandos Git Essenciais - 2

```bash
git clone <link-do-repositorio>   # clonar repositório
git pull                          # atualizar repositório
git add .                         # adicionar alterações
git commit -m "Atualização"       # confirmar alterações
git push                          # enviar ao GitHub

```

**Exemplo:**

```bash
git clone https://github.com/vaamonde/linuxmint
git pull
git add .
git commit -m "SENAC Tatuapé"
git push

```

---

## Atualizar ou Baixar Drivers (Kernel OEM) no Ubuntu

Este passo a passo mostra como verificar sua versão atual do kernel, atualizar o sistema e instalar uma versão **OEM** do kernel para melhorar compatibilidade de drivers.

---

## 1. Verificar a versão atual do kernel

No terminal, execute:

```
sudo uname -a
```

Exemplo de saída:

```
6.14.0-35-generic
```

O ponto importante é identificar:

- A **versão** do kernel.

- Se ele está marcado como generic.

---

## Atualizar os repositórios

Ainda no terminal:

```
sudo apt update
```

---

## Procurar versões disponíveis do Kernel OEM

Digite o início do comando e pressione TAB para listar todas as opções:

```
sudo apt install linux-oem-
```

O sistema exibirá versões como:

- linux-oem-24.04a

- linux-oem-24.04b

- linux-oem-24.04d (exemplo mais atual)

Escolha a mais recente e instale:

```
sudo apt install linux-oem-24.04d
```

## Reiniciar o sistema

Após a instalação:

```
sudo apt reboot
```

---

## Confirmar a instalação do novo kernel

Depois que o sistema reiniciar, verifique novamente:

```
sudo uname -a
```

A nova saída deve mostrar algo como:

```
6.17.0-1005-oem
```

Se aparecer oem no final e a versão estiver atualizada, está tudo correto.

## Observação

- A versão OEM costuma oferecer:
- Melhor suporte a hardware recente.
- Drivers otimizados.
- Correções específicas fornecidas pelos fabricantes.
