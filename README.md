<a name="topo"></a>

<div align="center">

  <img src="https://github.com/Facund3s/NuvioTvRoku/blob/main/pictures/Nuvio.gif?raw=true" alt="Nuvio" width="200" />

  <br />
</div>

<p align="center">
  <a href="https://discord.gg/streamvio"><img src="https://img.shields.io/badge/Comunidade_Brasil-Discord-blue?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://discord.com/invite/YvCqRYe9gw"><img src="https://img.shields.io/discord/1539847210143981619?label=Membros&logo=discord&logoColor=white" alt="Discord Online"></a>
  
<h1 align="center">Nuvio TV para ROKU</h1>

**O aplicativo foi melhorado para conter opções personalizáveis assim como as versões Android Tv e Desktop do [Nuvio Oficial](https://github.com/NuvioMedia). **

<p align="center">
<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/c2b04354-4e31-4917-a861-48bdcebde4a4" />

  <br />
</div>

## Busca e navegação

- O teclado QWERTY fica na parte inferior da tela, com bloco numérico, espaço e teclas para apagar um caractere ou limpar a pesquisa.
- A busca começa após dois caracteres e uma breve pausa na digitação. Os resultados aparecem acima das teclas.
- Pressione **↑** na primeira linha do teclado para acessar os resultados ou o histórico. Use **Voltar** para retornar ao teclado.
- O menu lateral pode abrir em duas etapas. Pressione **←** uma vez para navegar pelos ícones e outra para ver os nomes. Você pode desativar essa opção.

## Tela inicial e carrosséis

<div align="center">

Escolha quantos pôsteres inteiros aparecem em cada carrossel antes da expansão.

| Tamanho das capas | Pôsteres por carrossel | Dimensões em Full HD |
| :---: | :---: | :---: |
| Maior | 6 | 232 × 348 px |
| Padrão | 7 | 200 × 300 px |
| Menor | 8 | 176 × 264 px |

</div>

<div align="center">
  <table>
    <tr>
      <td align="center" style="padding: 8px;">
        <img src="https://github.com/user-attachments/assets/2d57cc18-0388-4ada-9bfe-1e7367218b3c" alt="Imagem com 8 carrosseis" width="350">
        <br>
        <sub>Tema com 8 carrosséis</sub>
      </td>
      <td align="center" style="padding: 8px;">
        <img src="https://github.com/user-attachments/assets/58668338-4cf3-4b97-9dda-2ebbe44ee889" alt="Imagem com 7 carrosseis" width="350">
        <br>
        <sub>Tema com 7 carrosséis</sub>
      </td>
    </tr>
    <tr>
      <td colspan="2" align="center" style="padding: 8px;">
        <img src="https://github.com/user-attachments/assets/f03a9b0a-903e-4d89-b554-3434531ea134" alt="Imagem com 6 carrosseis" width="350">
        <br>
        <sub>Tema com 6 carrosséis</sub>
      </td>
    </tr>
  </table>
</div>

- O pôster em foco se expande e ocupa o espaço de mais uma capa. A grade e os cartões horizontais mantêm as dimensões anteriores.
- As capas e o seletor passaram a usar o mesmo raio de referência de 22 px. O contorno foi reduzido de 6 para 3 px em Full HD.
- Correção dos cantos escuros, da capa duplicada durante a expansão e do desalinhamento dos degradês em cartões verticais, quadrados, horizontais e expandidos.
- O app usa recorte nativo nos aparelhos compatíveis e recorte em faixas nos demais.

## Continuar assistindo

- Ao selecionar um filme ou uma série, o app abre os detalhes por padrão. Você também pode abrir as fontes diretamente ou reservar os detalhes para os próximos lançamentos.
- Com miniaturas ativadas e desfoque desligado, o cartão busca a imagem do episódio pela série, temporada e número do episódio. Isso também vale para lançamentos futuros, respeitando a proteção contra spoilers.
- Quando necessário, o app consulta o TMDB, se configurado, e o TVmaze para séries com identificação IMDb.
- O fundo da série deixou de ser salvo como miniatura do próximo episódio. Se nenhuma imagem estiver disponível, o cartão pode exibir apenas texto e data.
- As informações do título selecionado aparecem mais cedo. Imagens carregadas com atraso de seleções anteriores deixaram de substituir a imagem atual.

## Player e reprodução

### Avanço e retrocesso

Na barra de progresso, toque em **←** ou **→** para voltar ou avançar 10 segundos. Mantenha a seta pressionada para percorrer o vídeo e solte para retomar a reprodução no ponto escolhido.

### Fontes MKV

Em **Configurações → Reprodução → Pular fontes MKV**, escolha se o player deve procurar uma alternativa ao encontrar um arquivo MKV. A opção vem **ativada por padrão**. Se nenhuma alternativa estiver disponível, o player ainda tenta abrir o MKV.

### Seleção de fontes

- O modo **Manual** abre a lista de fontes para filmes e episódios, inclusive pelo seletor de episódios do player. Nesse modo, o último link salvo e a fonte preferida da série deixam de iniciar a reprodução automaticamente.
- A lista permite retomar do ponto salvo. Os modos de melhor qualidade e correspondência por expressão regular continuam disponíveis.
- O painel acompanha o carregamento das opções e identifica a fonte em uso.
- Um único destaque desliza entre os cartões e acompanha a altura de cada um nos modos App e Addon. O Roku controla a velocidade da transição.
- O painel técnico mostra informações de reprodução, incluindo áudio e segmentos quando disponíveis. Pressione **✱** para fechá-lo.

## Estilo Fusion e formatação das fontes

Em **Configurações → Estilo Fusion**, escolha como exibir as fontes e pressione **OK** para aplicar a mudança imediatamente.

| Modo | Apresentação |
| --- | --- |
| **App** (padrão) | Usa a organização do aplicativo e seus indicadores visuais (badges). |
| **Addon** | Exibe dois cartões por tela, usa a largura disponível para o texto e preserva as quebras de linha e os emojis do addon. Oculta os badges do app. |

No modo **Addon**, pressione **✱** para abrir o texto completo com rolagem.

<div align="center">
  
 <img src="https://github.com/user-attachments/assets/414914d2-a50a-4178-b357-48cf5cad1c0e" alt="Estilo Fusion" width="720" />

   <br />
</div>

### Badges e regras

- Importe badges da conta Nuvio ou informe a URL HTTPS de um pacote JSON. As regras ficam salvas por perfil e podem ser restauradas para o padrão da TV.
- Compatibilidade ampliada com pacotes personalizados e expressões regulares. O app analisa os dados da fonte em conjunto e, quando necessário, linha por linha.
- Os badges se distribuem conforme a largura disponível. Quando uma imagem falha, o app exibe uma alternativa em texto.

### Emojis

- Suporte a Twemoji nos cartões e no texto completo do modo Addon, com 110 imagens locais, carregamento sob demanda e cache em memória.
- Reconhecimento de bandeiras e emojis compostos, com ajustes de alinhamento e quebra automática de linha.
- Correção das cores de imagens e emojis nos cartões de fontes.

## Avaliações do MDBList

As notas aparecem junto ao IMDb, com os logos e as cores dos serviços habilitados. A faixa exibe apenas as avaliações disponíveis e reserva espaço para tipo de conteúdo, ano, gêneros e duração.

| Serviço, em ordem de exibição | Formato |
| --- | --- |
| IMDb | Uma casa decimal |
| TMDB | 0 a 100 pontos |
| Rotten Tomatoes — Crítica | Porcentagem |
| Trakt | 0 a 100 pontos |
| Letterboxd | Uma casa decimal |
| Rotten Tomatoes — Público | Porcentagem |
| Metacritic | 0 a 100 pontos |

O app usa a nota IMDb do catálogo como alternativa. A seção duplicada de notas foi removida e as avaliações individuais dos episódios continuam separadas.

<div align="center">
  
 <img src="https://github.com/user-attachments/assets/9d7cdae2-440e-4aa9-b5ba-408e25568b77" alt="Estilo Fusion" width="720" />

   <br />
</div>

## Addons e catálogos

- O gerenciador exibe logo, nome, descrição, versão, estado de ativação, recursos e catálogos de cada addon.
- Você pode ativar, desativar, sincronizar e reordenar addons. A remoção exige confirmação.
- O app reaproveita informações já carregadas e preserva a seleção durante a navegação pelas listas.
- Em **Catálogos**, confira as linhas visíveis na tela inicial, altere a ordem e oculte as que preferir.

<div align="center">
  
 <img src="https://github.com/user-attachments/assets/7fbc34a7-e043-4ed1-aec2-2ee9b2dcc7d8" alt="Estilo Fusion" width="720" />

   <br />
</div>

## Interface e perfis

- Menus, configurações e janelas ganharam fundos escuros, contornos mais finos e seleção clara com texto escuro. O efeito de vidro foi removido.
- Ajustes de recortes, molduras e degradês em episódios, elenco, recomendações e trailers.
- A seleção de perfis passou a usar o fundo sólido `#121212`.
- A Roku salva localmente, por perfil, a ação de **Continuar assistindo** e o modo de seleção de fontes. A sincronização da conta preserva essas escolhas. A preferência de avanço automático entre episódios continua valendo.
- A seção **Sobre** reúne versão, build, autoria, créditos e link do repositório.

## Abertura e atualizações

- A nova abertura animada do Nuvio usa 36 quadros e uma transição gradual para evitar a fragmentação do logotipo. Você pode pular a animação.
- O app carrega seis imagens por vez, libera as anteriores e mantém o quadro atual até o próximo ficar pronto.
- Proteções contra falhas na animação e elementos gráficos ausentes melhoram a inicialização em modelos antigos. Novos registros ajudam no diagnóstico.
- Após uma atualização, o aviso mostra a versão e a build instaladas. As novidades ficam disponíveis offline. Selecione **Ver mais** e use **↑** e **↓** para percorrer as páginas.

<div align="center">
  
 <img src="https://github.com/user-attachments/assets/94ac3c65-740a-4c83-9ce3-2de946c3af79" alt="Estilo Fusion" width="720" />

   <br />
</div>

## Desempenho e estabilidade

- A tela inicial reaproveita solicitações repetidas e pode exibir os primeiros carrosséis enquanto os demais ainda estão carregando.
- Se nenhum conteúdo aparecer após 20 segundos, pressione **OK** para tentar novamente.
- Melhorias no cache, no tratamento de respostas inválidas e na leitura da configuração opcional do TMDB.
- Remoção de imagens sem uso e otimização do pacote de instalação.
- Ampliação das traduções em 11 idiomas, incluindo as opções de tamanho dos pôsteres.

## Atalhos do controle remoto

| Ação | Comando |
| --- | --- |
| Voltar ou avançar 10 segundos | Toque em **←** ou **→** na barra de progresso. |
| Percorrer o vídeo continuamente | Segure **←** ou **→** e solte no ponto desejado. |
| Expandir o menu lateral em duas etapas | Pressione **←** duas vezes com a opção ativada. |
| Acessar resultados ou histórico | Pressione **↑** na primeira linha do teclado. |
| Retornar ao teclado | Pressione **Voltar** nos resultados. |
| Ler o texto completo de uma fonte | Pressione **✱** no modo Addon. |
| Fechar o painel técnico | Pressione **✱** com o painel aberto. |
| Percorrer as novidades | Use **↑** e **↓** em **Ver mais**. |
| Repetir o carregamento da tela inicial | Pressione **OK** após 20 segundos sem conteúdo. |

## Instalação

1. Abra a página de [Releases do Nuvio TV para Roku](https://github.com/Facund3s/NuvioTvRoku/releases) e localize a ultima versão.
2. Em **Assets**, baixe o arquivo **`v2.1-beta.zip`**.
3. Com o modo desenvolvedor ativado na Roku, acesse o instalador de aplicativos e envie o ZIP **sem descompactar**.
4. Aguarde a instalação, abra o aplicativo e selecione seu perfil. O aviso de atualização aparece quando a tela inicial é carregada.

> [!IMPORTANT]
> Para instalar na Roku, use o arquivo `aexemplo.zip`. Os arquivos **Source code** gerados automaticamente pelo GitHub contêm a documentação do repositório e não incluem o pacote de instalação.

---

**Nuvio TV para Roku · v2.1-beta · Build 200**  
[Repositório do projeto](https://github.com/Facund3s/NuvioTvRoku)

## Créditos

**Edição pessoal baseada na Build 164 beta de [barrospxpb/NuvioTV-Roku](https://github.com/barrospxpb/NuvioTV-Roku).**

## Origem e licença

Esta é uma versão modificada por Facund3s em 22 de dezembro de 2026. O pacote preserva a licença GNU GPL v3 e os créditos em `LICENSE` e `SOURCE-AND-LICENSE.txt`.

**SHA-256 do ZIP** `6588ac24f226d9faa46686f90440ed0e38e9f91bfe1b0037a1bc26da2b455de0`
