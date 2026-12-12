# Gabarito — agente de prova

Instaladores do agente do **Gabarito**, o sistema de provas no computador. O agente roda no computador do aluno e,
durante a prova, fecha o que o professor não liberou. O bloqueio só termina quando o professor finaliza a prova.

## Downloads

Na aba **Releases** (última versão):

| Arquivo | Para quê |
|---|---|
| `provas-agent.exe` | Windows 10 ou 11 |
| `provas-agent-linux-x64` | Linux com sessão X11 (não Wayland) |
| `provas-agent.cer` | Certificado do agente (opcional; só se a TI do campus confiar nele) |

O SHA-256 de cada arquivo está na descrição da Release. Para conferir no Windows: `certutil -hashfile provas-agent.exe SHA256`; no Linux: `sha256sum provas-agent-linux-x64`.

**Requisitos:** Edge, Chrome, Chromium ou Brave instalado. No Linux, também o `wmctrl` (`sudo apt install wmctrl`).

## Como instalar

O jeito mais simples é pela própria página do sistema, porque os scripts de instalação já vêm com o endereço do
servidor da sua escola:

1. Abra a página **Entrar na prova** do sistema (`/aluno`).
2. Em **Primeira vez neste computador? Instale o agente**, baixe o instalador do seu sistema.
3. Execute-o.
   - **Windows:** dê dois cliques em `instalar-protocolo.bat`. Não precisa de administrador.
   - **Linux:** `sh instalar-protocolo.sh`.
4. Volte à página do aluno e use o botão **Entrar na prova**. O agente abre com o servidor e o código preenchidos.

O instalador baixa o agente deste repositório e registra o endereço `provas://` para o seu usuário. Windows pode mostrar o aviso
"editor desconhecido", porque o certificado é autoassinado: escolha **Mais informações → Executar assim mesmo**.

### Instalação pela TI do campus (todos os usuários)

Execute como administrador, de preferência por GPO, Intune ou SCCM, com `provas-agent.exe` na mesma pasta do script:

- **Windows:** `instalar-campus.bat /quiet` (acrescente `/trustcert` para instalar `provas-agent.cer` como confiável)
- **Linux:** `sudo sh instalar-campus.sh`

Nesse modo o servidor fica fixo em um arquivo de configuração protegido, e links para outro servidor são recusados.

### Usar sem instalar

Também dá para executar o agente direto, sem registrar nada no computador:

```
provas-agent.exe --server https://SEU-SERVIDOR --code ABC123 --name "Nome do aluno"
```

No Linux, use `chmod +x provas-agent-linux-x64` e depois `./provas-agent-linux-x64` com os mesmos argumentos.

## Como desinstalar

### Instalação por usuário (protocolo)

**Windows.** Execute de novo o `instalar-protocolo.bat` com `/u`:

```
instalar-protocolo.bat /u
```

Se você não tem mais o script, abra o **Prompt de Comando** e rode:

```
reg delete "HKCU\Software\Classes\provas" /f
rmdir /s /q "%LOCALAPPDATA%\ProvasAgent"
del /q "%TEMP%\provas-agent-resume.json"
```

**Linux.** Execute de novo o script com `--uninstall`:

```
sh instalar-protocolo.sh --uninstall
```

Ou, sem o script:

```
rm -rf ~/.local/share/provas-agent ~/.local/share/applications/provas-agent.desktop /tmp/provas-agent-resume.json
update-desktop-database ~/.local/share/applications
```

### Instalação pela TI do campus

Execute como administrador:

- **Windows:** `instalar-campus.bat /u /quiet`
- **Linux:** `sudo sh instalar-campus.sh --uninstall`

Isso remove o agente, o arquivo de configuração e o registro de `provas://`. O certificado instalado com `/trustcert`
**não** é removido sozinho; a TI pode tirá-lo do repositório de certificados do Windows, se quiser.

### Se você só baixou o arquivo

Quem usou o agente sem instalar (`--server ... --code ...`) não precisa desinstalar nada: basta apagar o arquivo baixado.

## Dúvidas comuns

- **O botão "Entrar na prova" não abre o agente.** Confirme que o instalador terminou sem erro e que o navegador permitiu abrir o aplicativo. Se continuar, reinstale.
- **No Linux nada é bloqueado.** O agente precisa de uma sessão X11 e do `wmctrl`. No Wayland o bloqueio não funciona.
- **Sumiu o aviso de segurança e quero confirmar o arquivo.** Compare o SHA-256 com o da Release.
