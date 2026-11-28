---
name: exportar-skill
description: Valida e empacota skills deste repositório no formato aceito pelo claude.ai (.skill e .zip), pronto para substituir a versão instalada na conta. Use quando o usuário disser "exporte a skill", "gere o pacote da skill", "prepare a skill para upload", "promova a substituição da skill na conta" ou "/exportar-skill" seguido do nome.
---

# Exportar skill para a conta

Empacota uma ou mais skills de `skills/` para upload em **Configurações → Capacidades → Skills** do claude.ai, substituindo a versão antiga.

## Passos

1. **Identifique as skills.** Use os nomes informados. Sem nome, compare `skills/` com as skills instaladas na conta (pasta `~/.claude/skills/synced/`, quando existir) e liste as que estão mais novas ou mais completas no repositório.
2. **Ajuste o cabeçalho.** O claude.ai só aceita no frontmatter as chaves `name`, `description`, `license`, `allowed-tools`, `metadata` e `compatibility`. Mova qualquer outra chave (por exemplo `version`, `triggers`, `category`) para dentro de `metadata`, com valores em texto simples. A `description` deve ter no máximo 1024 caracteres e conter as frases de ativação.
3. **Valide e empacote** a partir da pasta do `skill-creator`:

   ```bash
   cd skills/skill-creator
   python3 -m scripts.package_skill ../<nome-da-skill> ../../dist
   cp ../../dist/<nome-da-skill>.skill ../../dist/<nome-da-skill>.zip
   ```

   O script recusa o pacote se a validação falhar. Corrija o erro indicado e rode de novo.
4. **Confira o conteúdo** com `unzip -l dist/<nome-da-skill>.zip`: a pasta da skill deve estar na raiz do arquivo, com o `SKILL.md` dentro dela.
5. **Entregue os arquivos** ao usuário e oriente a substituição:
   1. abrir **Configurações → Capacidades → Skills** no claude.ai;
   2. excluir ou desativar a versão antiga, para não manter dois comandos com o mesmo nome;
   3. clicar em **Fazer upload de skill** e enviar o `.zip`;
   4. abrir uma nova conversa e testar o comando.

## Regras

- Não altere o conteúdo jurídico da skill ao exportar. Só o cabeçalho pode ser ajustado para passar na validação.
- Se a versão da conta tiver algo que a do repositório não tem, avise antes de empacotar, para que nada se perca na substituição.
- A substituição na conta é feita pelo usuário. Não afirme que a skill foi atualizada na conta antes de ele confirmar o upload.
