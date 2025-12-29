# pos-install-my-fedora
Guia de pós instalação da distro Fedora no meu computador

Este arquivo foi pensado para ser o meu **"Manual de Sobrevivência no Fedora"**. O objetido é concentrar todas as linhas de comandos pode copiá-lo diretamente para um repositório no GitHub ou salvá-lo localmente como `setup-fedora.md`.

---

```markdown
# 🐧 Guia Completo: Fedora Workstation para Dev & Gaming
Este documento consolida a configuração de um setup focado em **Desenvolvimento Web (Python/Node)** e **Gaming de alta performance** para hardware AMD (Ryzen 7 7700 + Radeon RX 9060 XT).

---

## 1. 🛠️ Primeiros Passos e Base do Sistema
Configuração de repositórios essenciais para garantir drivers e codecs atualizados.

```bash
# Atualização inicial
sudo dnf upgrade --refresh -y

# Ativar Repositórios RPM Fusion (Free e Non-Free)
sudo dnf install [https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm](https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm) -E %fedora).noarch.rpm \
                 [https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm](https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm) -E %fedora).noarch.rpm -y

# Instalar codecs multimídia (para streaming e edição)
sudo dnf groupupdate core -y

```

---

## 2. 💻 Ambiente de Programação

Configuração de linguagens, ferramentas de isolamento e IDE.

### Python e Web Core

```bash
# Dependências de compilação e Python
sudo dnf install python3-pip python3-devel gcc nodejs -y

# VS Code (Repositório Oficial)
sudo rpm --import [https://packages.microsoft.com/keys/microsoft.asc](https://packages.microsoft.com/keys/microsoft.asc)
sudo sh -c 'echo -e "[code]\nname=Visual Studio Code\nbaseurl=[https://packages.microsoft.com/yumrepos/vscode](https://packages.microsoft.com/yumrepos/vscode)\nenabled=1\ngpgcheck=1\ngpgkey=[https://packages.microsoft.com/keys/microsoft.asc](https://packages.microsoft.com/keys/microsoft.asc)" > /etc/yum.repos.d/vscode.repo'
sudo dnf install code -y

```

### Virtualização com Podman (Substituindo Docker)

O Podman é nativo e dispensa o uso de daemon como root.

```bash
# Instalar Podman e ferramentas de compatibilidade
sudo dnf install podman podman-docker podman-compose -y

# Configurar busca automática no Docker Hub
# Edite: /etc/containers/registries.conf
# Adicione: unqualified-search-registries = ['docker.io', 'quay.io']

```

---

## 3. 🎮 Gaming & Performance (AMD Setup)

Otimização para extrair o máximo da RX 9060 XT e do Ryzen 7700.

### Drivers e Lançadores

```bash
# Suporte Vulkan (Essencial para Proton/Wine)
sudo dnf install mesa-vulkan-drivers mesa-vulkan-drivers.i686 vulkan-loader vulkan-loader.i686 -y

# Steam, MangoHud (Monitor), GOverlay (Interface) e Gamemode (Otimizador)
sudo dnf install steam mangohud goverlay gamemode gamescope -y

# Heroic Games Launcher (Epic/GOG) via Flatpak
flatpak install flathub com.heroicgameslauncher.hgl -y

```

### Dicas de Performance:

* **No Steam:** Nas propriedades do jogo, use: `gamemoderun mangohud %command%`
* **Proton:** Instale o `ProtonUp-Qt` (Flatpak) para gerenciar versões do **GE-Proton**.
* **BIOS:** Certifique-se de que o **Resizable BAR (SAM)** está ativado.

---

## 4. 🎨 Personalização e UX (GNOME)

Transformando a interface para produtividade e estética.

**Gerenciador de Extensões (Interface Recomendada):**
`flatpak install flathub io.mattjakeman.ExtensionManager`

### Extensões Recomendadas:

| Extensão | Função |
| --- | --- |
| **Dash to Dock** | Barra de tarefas persistente na área de trabalho. |
| **Blur my Shell** | Adiciona desfoque (blur) moderno à interface. |
| **Forge** | Tiling Window Manager (organiza janelas lado a lado automaticamente). |
| **Vitals** | Monitora Temp/Uso da CPU e GPU na barra superior. |
| **Clipboard Indicator** | Histórico de tudo que foi copiado (CTRL+C). |
| **Caffeine** | Ícone para impedir que o PC entre em suspensão durante estudos. |

---

## 5. 📑 Manutenção Rápida

Comandos para manter o sistema limpo.

* **Limpar cache do DNF:** `sudo dnf clean all`
* **Remover pacotes órfãos:** `sudo dnf autoremove`
* **Atualizar Flatpaks:** `flatpak update`

```

---

### Próximos passos sugeridos:
1. **GitHub:** Se você quiser que eu te ajude com os comandos específicos para criar o repositório e subir esse arquivo agora mesmo, é só avisar.
2. **Bash/Zsh:** Gostaria de personalizar o seu terminal (o prompt) para que ele mostre a branch do Git e o ambiente Python ativo de forma visual?

```
