# Registro de verificações — SeguraLab

| Incidente | Causa identificada | Correção realizada | Evidência antes/depois |
|---|---|---|---|
| SEC-01 | `buscar()` montava o SQL concatenando o texto digitado (`LIKE '%...%'`) e o id do perfil. | `PreparedStatement` com `?` para o autor e para o termo; `\`, `%` e `_` escapados com `ESCAPE '\'`. | Antes: busca por `'` gerava erro 500 / `' OR '1'='1` alterava a consulta. Depois: `'`, `%`, `_` e `' OR '1'='1` retornam `[]` (200); `PROJETOR` encontra o chamado 101; Rafael vê os 4 chamados. |
| SEC-02 | `app.js` usava `descricao.innerHTML = c.descricao`. | Trocado por `textContent`. | Antes: `<b>Exemplo</b>` aparecia em negrito. Depois: aparece literalmente como `<b>Exemplo</b>` na listagem e no detalhe. |
| SEC-03 | `detalhar()` não comparava o autor do chamado com o perfil da sessão. | Verificação no servidor: se não é suporte e o autor ≠ sessão, lança 403. | Antes: Beatriz acessava `/api/chamados/103` (200). Depois: 403; Beatriz em 101 → 200; Rafael em 103 → 200. |
| SEC-04 | `criar()` salvava os campos sem validar. | `trim()` e validação no servidor: título 3–80, descrição 5–400, prioridade BAIXA/MEDIA/ALTA, senão 400. | Depois: título `ab` → 400; descrição só com espaços → 400; prioridade `X` → 400; título com 81 caracteres → 400; chamado válido (com `<b>`) → 201. |
| SEC-05 | O `catch (Exception)` devolvia stack trace, ambiente e URL do banco na resposta; `parseInt` sem tratamento. | `NumberFormatException` → 400; 500 com mensagem genérica; `printStackTrace()` só no servidor. | Antes: `/api/chamados/abc` → 500 com stack trace. Depois: `abc` → 400 "Protocolo invalido."; `999` → 404; erro interno → 500 "Erro interno. Tente novamente mais tarde." |
