# Arquitetura do protótipo

O Muse Coder for Mobile é uma IDE mobile-first com agente de IA.

## Módulos

- **Projetos** — criação a partir de modelos: app web, landing page,
  JavaScript puro, app com banco de dados ou em branco
- **Editor** — destaque de sintaxe, números de linha, barra de símbolos
  para o dedo e salvamento automático
- **Chat com IA** — o usuário descreve o que quer em português, a IA propõe
  código e a aplicação é feita com um toque, sempre com confirmação
- **Preview** — resultado ao vivo em modo celular ou computador
- **Terminal** — comandos e execução de JavaScript
- **Banco de dados por projeto** — tabelas com colunas tipadas
  (texto, número, sim/não, data) e registros editáveis pelo celular.
  O código do app acessa o banco com `db.list`, `db.insert`,
  `db.update` e `db.remove`
- **Exportação completa** — .ZIP com código, estrutura de pastas e pasta
  `database/` (schema, JSON e CSV por tabela e `banco.sql` restaurável),
  salvamento no Google Drive pelo compartilhamento do aparelho e envio
  direto para hospedagem via FTP/FTPS

## Princípios

1. Mobile-first de verdade: cada tela é desenhada para o polegar
2. A IA propõe, o usuário aprova: nada é aplicado sem confirmação
3. O projeto é do usuário: exportação completa, sem aprisionamento
4. Senhas de FTP são usadas só no envio e nunca ficam salvas
