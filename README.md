[README.md](https://github.com/user-attachments/files/36447411/README.md)
# USB Disk Explorer

<img width="628" height="481" alt="000" src="https://github.com/user-attachments/assets/026b616c-1921-4add-8543-24dcc5f75d49" />


---

## 🇧🇷 Português (Brasil)

Programa **portátil** para Windows 10 e 11 que mostra um aviso ao lado do relógio sempre que você conecta um pendrive, HD externo ou cartão SD, com um botão para abrir o dispositivo no Explorador de Arquivos com um clique.

### Recursos

- Aviso ao lado do relógio ao conectar dispositivos de armazenamento USB (pendrive, HD/SSD externo, leitor de cartão)
- Botão **Explorar Dispositivo** que abre a unidade no Explorador de Arquivos
- Ícone na bandeja do sistema (clique para abrir as configurações, botão direito para sair)
- **Iniciar com o Windows**: ativado por padrão, pode ser desativado
- **Iniciar minimizado na bandeja**: ativado por padrão, pode ser desativado
- **Tema** escuro (padrão) e claro
- **Idioma** Português (Brasil) e English, usando o idioma do sistema por padrão
- Portátil: sem instalador e sem dependências; as configurações ficam em `USBDiskExplorer.ini`, ao lado do `.exe`
- Instância única: abrir o programa de novo mostra a janela de configurações do que já está rodando

### Como usar

1. Baixe o `USBDiskExplorer.exe` e coloque em qualquer pasta.
2. Execute. O programa vai para a bandeja do sistema (perto do relógio).
3. Conecte um pendrive: o aviso aparece e basta clicar em **Explorar Dispositivo**.

Para abrir as configurações, clique no ícone da bandeja. Se não vir o ícone, clique na seta `^` ao lado do relógio.

> Se mover o `.exe` de pasta, abra-o uma vez: o caminho do início automático é atualizado sozinho.
>
> O Windows SmartScreen pode avisar que o editor é desconhecido, pois o `.exe` não é assinado digitalmente. Clique em **Mais informações → Executar assim mesmo**.

### Configurações

| Opção | Padrão |
|---|---|
| Iniciar com o Windows | Ativado |
| Iniciar minimizado na bandeja | Ativado |
| Tema | Escuro |
| Idioma | Idioma do sistema (português ou inglês) |

O início com o Windows usa a chave `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, sem precisar de permissão de administrador. Desativar a opção remove a entrada.

### Como funciona

- A janela principal (oculta) recebe `WM_DEVICECHANGE` / `DBT_DEVICEARRIVAL` do Windows.
- O tipo de barramento é verificado com `IOCTL_STORAGE_QUERY_PROPERTY`: USB, SD e MMC são aceitos. Unidades de CD/DVD, de rede e discos virtuais (VHD) são ignorados. Isso permite detectar HDs externos USB, que o Windows reporta como "disco fixo".
- O aviso é uma janela sem borda que não rouba o foco, posicionada no canto inferior direito da área de trabalho (acima da barra de tarefas). Ele fecha sozinho após cerca de 20 segundos.

### Compilar

Não precisa instalar nada: o Windows já traz o compilador C# (.NET Framework 4.x).

```bat
build.bat
```

Ou manualmente:

```bat
%WINDIR%\Microsoft.NET\Framework64\v4.0.30319\csc.exe /target:winexe /out:USBDiskExplorer.exe /win32icon:app.ico /resource:app.ico,app.ico /reference:System.Windows.Forms.dll /reference:System.Drawing.dll USBDiskExplorer.cs
```

O código usa apenas recursos do C# 5, para compilar com o `csc.exe` que vem com o Windows.

### Estrutura

```
USBDiskExplorer.cs   código-fonte (arquivo único)
app.ico              ícone do programa (também embutido no .exe)
build.bat            script de compilação
```

### Desinstalar

Desative **Iniciar com o Windows** nas configurações, saia pelo menu da bandeja e apague a pasta.

---

## 🇺🇸 English

A **portable** Windows 10/11 tool that shows a popup next to the clock whenever you plug in a USB flash drive, external HDD or SD card, with a one-click button to open the device in File Explorer.

### Features

- Popup next to the clock when a USB storage device is connected (flash drive, external HDD/SSD, card reader)
- **Explore Device** button that opens the drive in File Explorer
- System tray icon (left-click to open settings, right-click to exit)
- **Start with Windows**: enabled by default, can be turned off
- **Start minimized to tray**: enabled by default, can be turned off
- **Theme**: dark (default) and light
- **Language**: Português (Brasil) and English, following the system language by default
- Portable: no installer and no dependencies; settings are stored in `USBDiskExplorer.ini` next to the `.exe`
- Single instance: launching the program again shows the settings window of the running one

### Usage

1. Download `USBDiskExplorer.exe` and put it in any folder.
2. Run it. The program goes to the system tray (near the clock).
3. Plug in a flash drive: the popup appears, just click **Explore Device**.

To open the settings, click the tray icon. If you can't see it, click the `^` arrow next to the clock.

> If you move the `.exe` to another folder, run it once: the autostart path updates itself.
>
> Windows SmartScreen may warn about an unknown publisher because the `.exe` is not code-signed. Click **More info → Run anyway**.

### Settings

| Option | Default |
|---|---|
| Start with Windows | On |
| Start minimized to tray | On |
| Theme | Dark |
| Language | System language (Portuguese or English) |

Start with Windows uses the `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` registry key, so no administrator rights are needed. Turning the option off removes the entry.

### How it works

- The (hidden) main window receives `WM_DEVICECHANGE` / `DBT_DEVICEARRIVAL` from Windows.
- The bus type is checked with `IOCTL_STORAGE_QUERY_PROPERTY`: USB, SD and MMC are accepted. CD/DVD drives, network drives and virtual disks (VHD) are ignored. This lets it detect external USB hard drives, which Windows reports as "fixed disks".
- The popup is a borderless window that doesn't steal focus, placed at the bottom-right of the work area (above the taskbar). It closes by itself after about 20 seconds.

### Build

Nothing to install: Windows already ships with the C# compiler (.NET Framework 4.x).

```bat
build.bat
```

Or manually:

```bat
%WINDIR%\Microsoft.NET\Framework64\v4.0.30319\csc.exe /target:winexe /out:USBDiskExplorer.exe /win32icon:app.ico /resource:app.ico,app.ico /reference:System.Windows.Forms.dll /reference:System.Drawing.dll USBDiskExplorer.cs
```

The code only uses C# 5 features so it builds with the `csc.exe` that comes with Windows.

### Project layout

```
USBDiskExplorer.cs   source code (single file)
app.ico              program icon (also embedded in the .exe)
build.bat            build script
```

### Uninstall

Turn off **Start with Windows** in the settings, exit from the tray menu and delete the folder.
