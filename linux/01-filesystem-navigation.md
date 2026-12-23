# 01. Filesystem Navigation & Basic File Commands | Navegação no Sistema de Arquivos e Comandos Básicos

🇺🇸 **English** | 🇧🇷 **Português**

---

## 🇺🇸 English Version

Notes and practical examples from **LabEx** Linux labs covering directory navigation, file listing, creation, and file type inspection.

### 📍 Navigation & Directory Shortcuts

| Command / Symbol | Description | Practical Example |
| :--- | :--- | :--- |
| `pwd` | **Print Working Directory** — prints the full path of the current directory. | `pwd` → `/home/ambriizi/labs` |
| `.` | Represents the **current directory**. | `./script.sh` (runs a script in the current folder) |
| `..` | **Parent directory** — moves one level up in the directory tree. | `cd ..` |
| `~` | **Home directory** — shortcut to your personal user directory (e.g., `/home/pete`). | `cd ~` |
| `-` | **Previous directory** — switches back to the last directory you visited. | `cd -` |

---

### 📋 Listing Files (`ls`)

The `ls` command lists directory contents. Below are the most useful flags for daily operations and troubleshooting:

- `ls -a` — Show **all** files, including hidden files (starting with `.`).
- `ls -l` — Use **long format** (displays permissions, owner, size, and modification date).
- `ls -h` — Show **human-readable** file sizes (KB, MB, GB) when combined with `-l`.
- `ls -r` — **Reverse** the sort order.
- `ls -t` — Sort by **modification time** (newest first).
- `ls -S` — Sort by **file size** (largest first).
- `ls -d` — List the **directory itself** instead of its contents.

#### 💡 Useful Combinations in Operations
```bash
# List all files (including hidden) with permissions and human-readable sizes
ls -lah

# List log files ordered by most recently modified (great for incident triage)
ls -lht /var/log
```

---

### 📄 Creating & Inspecting Files (`touch` & `file`)

#### `touch`
Creates empty files (or updates the timestamp of an existing file).
```bash
touch server-check.log
```

#### `file`
Determines the real type of a file by inspecting its content, regardless of file extension.

- `file -i` — Show **MIME-style** information (e.g., `text/plain; charset=utf-8`).
- `file -b` — Use **brief mode** (omits the filename from the output).
- `file -L` — Follow **symbolic links** and classify their target files.
- `file -z` — Try to examine the contents inside **compressed files**.

```bash
# Check MIME type of a file without relying on its extension
file -i backup_data
```

---

## 🇧🇷 Versão em Português

Anotações e exemplos práticos dos laboratórios de Linux do **LabEx**, cobrindo navegação entre diretórios, listagem, criação e inspeção de tipos de arquivos.

### 📍 Navegação e Atalhos de Diretórios

| Comando / Símbolo | Descrição | Exemplo Prático |
| :--- | :--- | :--- |
| `pwd` | **Print Working Directory** — exibe o caminho completo do diretório atual. | `pwd` → `/home/ambriizi/labs` |
| `.` | Representa o **diretório atual**. | `./script.sh` (executa um script na pasta atual) |
| `..` | **Diretório pai** — sobe um nível na árvore de diretórios. | `cd ..` |
| `~` | **Diretório home** — atalho para o diretório pessoal do usuário (ex.: `/home/pete`). | `cd ~` |
| `-` | **Diretório anterior** — volta para o último diretório acessado. | `cd -` |

---

### 📋 Listagem de Arquivos (`ls`)

O comando `ls` lista o conteúdo de diretórios. Abaixo estão as opções mais úteis para operações diárias e diagnóstico de incidentes:

- `ls -a` — Mostra **todos** os arquivos, incluindo arquivos ocultos (iniciados com `.`).
- `ls -l` — Usa o **formato longo** (exibe permissões, dono, tamanho e data de modificação).
- `ls -h` — Exibe tamanhos em **formato legível** (KB, MB, GB) quando combinado com `-l`.
- `ls -r` — **Inverte** a ordem de classificação.
- `ls -t` — Ordena por **data de modificação** (mais recentes primeiro).
- `ls -S` — Ordena por **tamanho do arquivo** (maiores primeiro).
- `ls -d` — Lista o **próprio diretório** em vez do seu conteúdo.

#### 💡 Combinações Úteis em Operações
```bash
# Lista todos os arquivos (incluindo ocultos) com permissões e tamanhos legíveis
ls -lah

# Lista arquivos de log ordenados pelos mais recentes (ótimo para triagem de incidentes)
ls -lht /var/log
```

---

### 📄 Criação e Inspeção de Arquivos (`touch` e `file`)

#### `touch`
Cria arquivos vazios (ou atualiza o registro de data/hora de um arquivo existente).
```bash
touch server-check.log
```

#### `file`
Identifica o tipo real de um arquivo analisando seu conteúdo, independentemente da extensão.

- `file -i` — Exibe informações no formato **MIME** (ex.: `text/plain; charset=utf-8`).
- `file -b` — Usa o **modo resumido** (omite o nome do arquivo na saída).
- `file -L` — Segue **links simbólicos** e classifica os arquivos de destino.
- `file -z` — Tenta inspecionar o conteúdo dentro de **arquivos compactados**.

```bash
# Verifica o tipo MIME de um arquivo sem depender da extensão
file -i backup_data
```
