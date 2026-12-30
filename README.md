<p align="center">
  <img src="https://github.com/Facund3s/NuvioTvRoku/blob/main/pictures/Nuvio.gif?raw=true" width="280" alt="Nuvio TV">
</p>

# Nuvio TV para Roku

**Versão 2.0 · Build 169** — Edição pessoal baseada na Build 164 beta de [barrospxpb/NuvioTV-Roku](https://github.com/barrospxpb/NuvioTV-Roku).

## Instalação

1. Abra [Releases](https://github.com/Facund3s/NuvioTV-Roku/releases) e selecione a versão 2.0, Build 169.
2. Baixe o anexo **NuvioTV-Roku-v2.0-build169.zip**. O ZIP anexado inclui o código-fonte e os recursos do canal. Os arquivos automáticos “Source code” do GitHub contêm apenas a documentação deste repositório.
3. No instalador de aplicativos da Roku em modo desenvolvedor, envie o ZIP sem descompactá-lo.

## Configurações

| Preferência | Caminho em Configurações | Padrão |
| --- | --- | --- |
| Capas por fileira | Layout → Pôster em foco → Pôsteres por carrossel | 7 |
| Continuar assistindo | Layout → Ao selecionar | Abrir detalhes |
| Escolha de fonte | Reprodução → Reprodução automática → Fontes | Manual |

## Alterações desde a Build 164 beta

### Capas e foco · Builds 165 a 167

- Reduzimos o contorno de 6 para 3 pixels no layout Full HD. A capa e o seletor usam a mesma curva de referência de 22 pixels.
- Removemos as peças escuras que simulavam cantos arredondados. Durante a expansão, o pôster original fica oculto para não aparecer atrás do cartão.
- A Build 167 substituiu as primeiras tentativas com máscaras por um efeito nativo nos aparelhos compatíveis e recorte em faixas nos demais. Ajustamos os degradês dos cartões verticais, quadrados, horizontais e expandidos.

### Continuar assistindo · Builds 165, 166 e 169

- Com miniaturas ativadas e desfoque desligado, o cartão horizontal do próximo episódio busca a imagem específica por série, temporada e episódio. Usa a miniatura disponível e consulta o TMDB quando configurado, com alternativa pelo TVmaze para séries com IMDb.
- O app deixou de gravar o fundo da série como miniatura do próximo episódio. Se nenhuma imagem estiver disponível, o cartão pode ficar apenas com texto e data.
- Ao selecionar um filme ou uma série, a ação padrão agora abre os detalhes. Também é possível abrir a fonte ou limitar os detalhes aos próximos lançamentos.

### Layout da página inicial · Build 168

- Escolha 6, 7 ou 8 pôsteres inteiros por carrossel antes da expansão. O padrão de 7 mantém as capas em 200 × 300 pixels. As outras opções usam 232 × 348 e 176 × 264.
- A expansão ocupa o espaço de mais uma capa. A grade e os cartões horizontais mantêm as dimensões anteriores.
- A opção recebeu tradução nos 11 arquivos de idioma, além do espanhol do aplicativo.

### Reprodução e perfis · Build 169

- O modo Manual agora abre a lista de fontes ao selecionar um filme ou episódio, inclusive pelo seletor de episódios do player. O último link salvo e a fonte preferida da série deixam de iniciar a reprodução nesse modo.
- A lista permite retomar do ponto salvo. Melhor qualidade e correspondência por expressão regular continuam disponíveis.
- O Roku guarda a ação de Continuar assistindo e o modo de seleção de fontes localmente por perfil. A sincronização da conta não sobrescreve essas duas escolhas. A preferência de avanço automático entre episódios permanece como estava.

### Validação

A correção visual da Build 167 foi confirmada em uma Roku. A Build 169 ainda precisa de validação completa no aparelho, incluindo miniaturas, contagem de pôsteres e seleção manual.

## Origem e licença

Esta é uma versão modificada por Facund3s em 22 de dezembro de 2026. O pacote preserva a licença GNU GPL v3 e os créditos em `LICENSE` e `SOURCE-AND-LICENSE.txt`.

**SHA-256 do ZIP** `6588ac24f226d9faa46686f90440ed0e38e9f91bfe1b0037a1bc26da2b455de0`
