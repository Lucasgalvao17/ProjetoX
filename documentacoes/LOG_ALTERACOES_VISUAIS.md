# Log de alterações visuais — ATILA V2

Data: 29/11/2026
Escopo: somente aparência (CSS em `views/tema.py` e documentação). Nenhuma regra de negócio, controller, página ou
função Python foi alterada.

## 1. Resumo

O sistema usa Streamlit e toda a identidade visual está em CSS dentro de `views/tema.py`. O `requirements.txt`
instala o Streamlit mais recente (1.67), que **removeu o BaseWeb** (atributos `[data-baseweb=...]`) e o
`stVerticalBlockBorderWrapper`. Quase todo o CSS de campos, abas, listas e do cartão do login usava esses nomes e
deixou de ter efeito. O resultado eram cards que não apareciam e telas sem estilo, principalmente no tema escuro.

A correção mantém os seletores antigos (versões antigas do Streamlit continuam iguais) e acrescenta os atuais,
baseados em `data-testid` e `role`.

## 2. Bugs corrigidos

| # | Problema | Onde | Causa | Correção |
|---|---|---|---|---|
| 1 | Cartão do formulário de login sumia no tema escuro | Login | Seletor do cartão dependia de `[data-baseweb="tab-list"]`; a borda nativa é quase transparente | Estiliza o `stVerticalBlock` que contém as abas |
| 2 | Formulários (`st.form`) sem moldura visível no escuro | Salas, Disciplinas | Borda nativa `rgba(30,27,46,.2)` sobre fundo escuro | Regra `stForm` com fundo, borda, raio e sombra |
| 3 | Campos brancos no tema escuro | Todas as páginas com formulário | Regras `[data-baseweb="input"]` sem efeito | Regras para `stTextInputRootElement`, `stNumberInputContainer`, `stTextAreaRootElement`, `stDateInputField`, `stTimeInputTimeDisplay` e selects |
| 4 | Lista suspensa e calendário claros no escuro | Selects e datas | `[data-baseweb="popover"]` inexistente | Regras para `*VirtualDropdown` e `stDateInputCalendar` |
| 5 | Ícones de "Atualizar" e "Modo claro" invisíveis no escuro | Dashboard, Login | Ícone herdava cor `rgb(30,27,46)` sobre fundo `rgb(31,26,46)` | Botão secundário com `color: var(--texto)` |
| 6 | Abas sem destaque laranja (indicador roxo quase invisível no escuro) | Salas, Usuários, Disciplinas, Agendamentos | `[data-baseweb="tab-highlight"]` inexistente | Estiliza `SelectionIndicator` em laranja, aba ativa em destaque |
| 7 | Atalhos do professor com larguras diferentes (174, 176 e 235px contra 316px dos indicadores) | Início do professor | `stElementContainer` com largura igual ao conteúdo | Contêiner e link com `width: 100%` |
| 8 | Legendas apagadas | Todas | Streamlit aplica `opacity: .6` sobre a cor | `opacity: 1` |
| 9 | Rótulos de indicadores cortados ou quebrados no meio da palavra em telas médias | Dashboards | Cinco colunas espremidas | Quebra só nos espaços e largura mínima das colunas com cards (quebram de linha) |
| 10 | Botão "Atualizar" e atalho "Analisar" cortados em telas médias | Dashboard admin | Coluna estreita | Largura mínima em colunas com botão/atalho |
| 11 | Contorno branco brilhante em volta das tabelas no escuro | Todas as tabelas | Segunda moldura interna invertida pelo filtro da tabela | `stDataFrameResizable` usa `--borda-tabela` (`#A9AFC8`) |
| 12 | Ícone de mostrar/ocultar senha invisível nos campos escuros | Login, Perfil | Ícone herdava cor escura | Cor `--texto-suave` nos botões do campo |
| 13 | Campos somente leitura ilegíveis | Meu Perfil | Texto desabilitado muito claro | Texto `--texto-suave`, fundo distinto |

## 3. Melhorias visuais

- Cartão do login e painel de boas-vindas com a mesma altura (28rem), sombra suave no cartão.
- Indicadores (`st.metric`) e atalhos com sombra leve e elevação no hover.
- Anel de foco em todos os campos (laranja no escuro, roxo no claro).
- Botões primários com sombra e elevação no hover.
- Mais espaço entre o título da página e o conteúdo.
- Cor de seleção de texto na identidade do sistema.
- Botão "Deploy" oculto (só aparece ao rodar localmente).

## 4. Commits (ordem de aplicação)

18 commits pequenos, um por mudança lógica:

1. `fix(login): exibe o cartão do formulário de login no tema escuro`
2. `style(login): cartão e painel de boas-vindas com a mesma altura`
3. `fix(formularios): exibe o st.form como cartão`
4. `style(campos): raio, transição e anel de foco nos campos`
5. `fix(tema-escuro): campos de formulário legíveis`
6. `fix(tema-escuro): lista suspensa e calendário com a superfície do tema`
7. `fix(tema-escuro): ícone dos botões secundários visível`
8. `fix(abas): indicador laranja e hierarquia de texto`
9. `fix(atalhos): atalhos do professor preenchem a coluna`
10. `style(cards): sombra suave e elevação no hover`
11. `fix(cards): rótulos longos quebram de linha em vez de cortar`
12. `fix(responsivo): cartões e botões quebram de linha em telas médias`
13. `fix(legenda): remove a opacidade que apagava o texto`
14. `fix(tema-escuro): moldura das tabelas sem contorno branco`
15. `fix(perfil): campos somente leitura legíveis e distintos`
16. `style(tema): acabamento visual`
17. `docs(layout): documenta a compatibilidade do tema com o Streamlit atual`
18. `docs: adiciona o log de alterações visuais`

## 5. Arquivos alterados

- `views/tema.py`: blocos `CSS`, `CSS_ESCURO` e `CSS_LOGIN` (apenas texto CSS; as funções `css_tema`, `iniciais`,
  `html_marca`, `html_usuario` e `html_hero_login` não mudaram).
- `documentacoes/DOCUMENTACAO_LAYOUT_DESIGN.md`: nova seção 14.1 (compatibilidade com o Streamlit).
- `documentacoes/LOG_ALTERACOES_VISUAIS.md`: este arquivo.

## 6. Como foi verificado

O app foi executado de verdade (Streamlit 1.67) com um Firestore falso local (`tests/fake_firestore.py`), com
dados de exemplo, e fotografado no Chrome em: tema claro e escuro; desktop (1440px), tablet (820px e 1000px) e
celular (390px); perfis administrador e professor; telas Login, Dashboard, Início do professor, Salas (lista e
formulário), Disponibilidade (calendário e lista suspensa abertos), Agendamentos, Nova Reserva, Disciplinas,
Usuários e Meu Perfil. As medidas de largura e as cores foram conferidas no navegador, não só a olho. Os testes
automatizados do projeto (`tests/`) não foram afetados, pois nenhum arquivo Python foi alterado.

Limitação: testado apenas com o Streamlit 1.67. As regras antigas foram mantidas para versões anteriores, mas não
foram executadas em outras versões.

## 7. Não alterado (exige mudança de código ou decisão do grupo)

- No celular o menu lateral abre por cima do conteúdo por causa de `initial_sidebar_state="expanded"` em
  `views/layout.py`. Sugestão: trocar por `"auto"`.
- O texto "Choose options" do filtro de salas (Agendamentos) vem do Streamlit em inglês e não pode ser trocado por CSS.
- O destaque do item ativo do menu lateral usa o estilo padrão do Streamlit: o link ativo não tem atributo próprio
  que permita estilizá-lo com segurança.
- `utils/serviceAccountKey.json` está versionado no repositório. Chaves de serviço devem ser revogadas e retiradas
  do histórico; o arquivo já consta no `.gitignore`, mas continua rastreado.
- Arquivos `__pycache__/*.pyc` estão versionados e mudam a cada execução (remover do controle com `git rm --cached`).
