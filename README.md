# NVIO para Claude, Codex y Antigravity

Plugin de NVIO para consultar campañas, crear borradores y preparar plantillas de correo desde el agente.

## Claude para Mac

En **Plugins → Add → Add marketplace → Add from a repository**, introduce `nvio/agent-plugins` e instala **NVIO**. Si tenías el plugin desde ZIP, usa la copia del catálogo para recibir versiones desde esa fuente.

### Claude Code

```sh
claude plugin marketplace add nvio/agent-plugins
claude plugin install nvio@nvio-tools
```

Activa **Auto-update** en **`/plugin` → Marketplaces → nvio-tools** o actualiza manualmente.

```sh
claude plugin marketplace update nvio-tools
claude plugin update nvio@nvio-tools
```

[Actualizaciones en Claude Code](https://code.claude.com/docs/en/plugins/host-marketplace#keep-users-up-to-date)

## Codex

```sh
codex plugin marketplace add https://github.com/nvio/agent-plugins.git
codex plugin add nvio@nvio-tools
```

## Antigravity

```sh
agy plugin install https://github.com/nvio/agent-plugins
```

Abre una sesión nueva y pide «Lista mis cuentas de NVIO». Autoriza tu cuenta de NVIO en el navegador cuando el agente lo solicite. En Antigravity también puedes abrir `/plugin`, expandir NVIO y pulsar **Sign in**.

[Guía de instalación de NVIO](https://mcp.nvio.ai/instalar)
