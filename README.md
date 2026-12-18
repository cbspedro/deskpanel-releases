# DeskPanel

Versões do DeskPanel para Windows 10 e 11 (só os pacotes; o código fica em outro repositório).

## Instalar

Abra o **PowerShell** (menu Iniciar › digite "PowerShell") e cole:

```powershell
irm https://github.com/cbspedro/deskpanel-releases/releases/latest/download/install.ps1 | iex
```

Não precisa ser administrador nem ter nada instalado. O Windows pede permissão de administrador uma vez, para liberar
a rede local no firewall. No fim, o painel abre no navegador e passa a iniciar sozinho com o Windows.

O DeskPanel se atualiza sozinho. Para remover: Configurações › Aplicativos › Aplicativos instalados › DeskPanel.

## Arquivos de cada versão

- `install.ps1`: o instalador acima.
- `DeskPanel.zip`: o `node.exe` oficial (assinado pela OpenJS Foundation) e os arquivos do DeskPanel.
- `latest.json`: versão, hash e assinatura do pacote, que o DeskPanel instalado confere antes de se atualizar.
