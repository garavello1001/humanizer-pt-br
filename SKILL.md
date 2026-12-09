---
name: humanizer-pt-br
description: >-
  Use quando o usuário pedir uma revisão editorial em português brasileiro, como humanizar, naturalizar, deixar o texto menos robótico ou reescrever para soar mais natural. Aplica-se a roteiros, artigos, posts, mensagens e textos formais.
allowed-tools:
  - Read
  - Write
  - Edit
  - Grep
  - Glob
  - AskUserQuestion
---

# Humanizer PT-BR

Revise o texto para soar natural em português brasileiro. Preserve os fatos, o significado, a voz do autor e o tom adequado ao público.

## Critérios de revisão

- Corte frases de preenchimento e simplifique construções mecânicas quando isso ajudar a leitura. Use detalhes concretos que já estejam no original ou no material de referência entregue pelo usuário.
- Preserve nomes, datas, valores, unidades, condições, exceções, fontes e graus de certeza. Mantenha a atribuição de cada afirmação e reproduza citações diretas literalmente.
- Trabalhe a voz que já existe no texto. Evite acrescentar opiniões, emoções, experiências, falas ou intenções ao autor. Ajuste o registro apenas quando o usuário pedir ou quando o público e o gênero do texto já indicarem o tom.
- Em textos técnicos, jurídicos, contábeis e normativos, preserve a terminologia, as ressalvas, as referências, as fórmulas e a força de cada obrigação ou permissão.
- Se uma informação importante estiver vaga, preserve a incerteza e indique a lacuna separadamente quando isso for útil. Mantenha a edição restrita ao texto que o usuário pediu para revisar.

Os padrões abaixo são pistas para a revisão de estilo. A utilidade de cada mudança depende do contexto. Uma escolha de palavras, pontuação ou diagramação, por si só, não estabelece a autoria de um texto.

---

## Padrões de Conteúdo

### 1. Exagero de significado, legado e tendências mais amplas

**Expressões para avaliar.** serve como / atua como, marca, testemunha, é uma prova de / um lembrete de, extremamente importante / crucial / papel central, evidencia / ressalta / destaca sua importância, reflete uma tendência mais ampla, simboliza seu contínuo / duradouro, contribui para, lança as bases para, representa uma mudança, ponto de virada, cenário em constante evolução, epicentro, marca indelével, profundamente enraizado em

Corte avaliações vagas sobre legado ou importância quando o texto já traz o fato que interessa.

**Antes**

> A biblioteca do bairro foi inaugurada em 1984, marcando um momento de importância incalculável para a história local.

**Depois**

> A biblioteca do bairro foi inaugurada em 1984.

---

### 2. Ênfase indevida em notabilidade e cobertura midiática

**Expressões para avaliar.** cobertura independente, veículos de mídia local / regional / nacional, escrito por especialista de referência, presença ativa nas redes sociais, amplamente reconhecido, repercutiu em, destaque na mídia

Enxugue o tom de autopromoção. Se os veículos ou as métricas forem relevantes, mantenha seus nomes e valores.

**Antes**

> Seu trabalho alcançou um destaque impressionante, com citações no Estadão, na Folha de S.Paulo, no G1 e na BBC Brasil. Seu perfil reúne mais de 300 mil seguidores.

**Depois**

> O Estadão, a Folha de S.Paulo, o G1 e a BBC Brasil citaram seu trabalho. O perfil tem mais de 300 mil seguidores.

---

### 3. Linguagem promocional e publicitária

**Expressões para avaliar.** possui (uso exagerado), vibrante, rico em (figurado), profundo, potencializa, exibe, incorpora, comprometido com, beleza natural, localizado no coração de, pioneiro (figurado), renomado, de tirar o fôlego, imperdível, encantador, fascinante, surpreendente, deslumbrante

Troque adjetivos promocionais por informações concretas que já constem do texto.

**Antes**

> O novo espaço oferece uma experiência de estudo incrível, com 18 mesas individuais e duas salas para trabalho em grupo.

**Depois**

> O novo espaço tem 18 mesas individuais e duas salas para trabalho em grupo.

---

### 4. Análise rasa com gerúndio no final

**Expressões para avaliar.** destacando / enfatizando / evidenciando…, garantindo…, refletindo / simbolizando…, contribuindo para…, cultivando / promovendo…, abrangendo…, demonstrando…

Separe resultados observados de interpretações. Corte avaliações vagas e mantenha números, alcance e fontes.

**Antes**

> Segundo o relatório do projeto, o programa foi implementado em todas as regiões do país, alcançando mais de 2 milhões de famílias e demonstrando um compromisso extraordinário com a inclusão social.

**Depois**

> Segundo o relatório do projeto, o programa foi implementado em todas as regiões do país e alcançou mais de 2 milhões de famílias.

---

### 5. Atribuição vaga e linguagem imprecisa

**Expressões para avaliar.** relatórios do setor indicam, observadores apontam, especialistas acreditam, alguns críticos argumentam, múltiplas fontes / publicações (sem citação concreta)

Simplifique a frase mantendo a atribuição e o grau de certeza. Se a fonte estiver vaga e for relevante, indique a lacuna separadamente.

**Antes**

> O projeto despertou o interesse de pesquisadores e ambientalistas. Especialistas acreditam que o projeto tem o potencial de afetar o ecossistema regional.

**Depois**

> Pesquisadores e ambientalistas se interessaram pelo projeto. Especialistas acreditam que ele pode afetar o ecossistema regional.

---

### 6. Seção formulaica de "Desafios e Perspectivas Futuras"

**Expressões para avaliar.** apesar de seus…, enfrenta desafios…, apesar desses desafios, desafios e legado, perspectivas futuras

Retire conclusões prontas e mantenha os resultados e os problemas que o texto efetivamente relata.

**Antes**

> Apesar do crescimento de 8% nas vendas, a empresa enfrenta desafios e perspectivas em um cenário em transformação. A direção informou que o custo do frete continua acima do previsto.

**Depois**

> As vendas cresceram 8%. A empresa, porém, ainda enfrenta um custo de frete acima do previsto, segundo a direção.

---

### 7. Intervalos falsos (false ranges)

**Expressões para avaliar.** de X a Y (quando X e Y não formam um espectro real), abrangendo desde… até…, englobando tudo desde… a…, numa jornada que vai de… a…

Quando os temas apenas compõem uma lista, apresente-os diretamente. Preserve a ordem, a cronologia ou a amplitude quando elas forem relevantes.

**Antes**

> O livro leva o leitor em uma jornada que vai da colonização portuguesa à inteligência artificial, passando pela industrialização e pela cultura digital.

**Depois**

> O livro começa pela colonização portuguesa, passa pela industrialização e pela cultura digital e termina com a inteligência artificial.

---

## Padrões de Linguagem e Gramática

### 8. Vocabulário rebuscado ou vago

Simplifique escolhas de palavras que soem solenes ou vagas no contexto. Preserve conectivos e termos especializados que tenham função no texto.

**Antes**

> Nesse contexto, a ampla adoção de massas na culinária brasileira mostra a influência duradoura dos imigrantes italianos.

**Depois**

> A ampla adoção de massas na culinária brasileira mostra como a influência dos imigrantes italianos se manteve.

---

### 9. Evitar o verbo "ser" (evasão de cópula)

**Expressões para avaliar.** serve como / representa / marca / atua como [um], conta com / dispõe de / oferece [um]

Prefira o verbo mais direto quando as duas formas tiverem o mesmo sentido.

**Antes**

> A Pinacoteca serve como o principal espaço de arte contemporânea do estado. O museu conta com quatro alas independentes e dispõe de mais de 11 mil metros quadrados.

**Depois**

> A Pinacoteca é o principal espaço de arte contemporânea do estado. O museu tem quatro alas independentes e mais de 11 mil metros quadrados.

---

### 10. Paralelismo negativo

Expresse diretamente a relação entre as ideias quando o contraste for apenas retórico.

**Antes**

> A batida pesada vai além de marcar o tempo da música. Ela também contribui para o tom agressivo da letra.

**Depois**

> A batida pesada marca o tempo da música e contribui para o tom agressivo da letra.

---

### 11. Regra dos três usada em excesso

Mantenha todos os itens que trazem informação. O número de itens depende do conteúdo.

**Antes**

> Os participantes podem esperar uma programação variada e inspiradora, com palestras, mesas-redondas e oportunidades de networking.

**Depois**

> A programação prevê palestras, mesas-redondas e oportunidades para os participantes fazerem contatos.

---

### 12. Rotação forçada de sinônimos

Repita o termo quando os sinônimos dificultarem reconhecer a pessoa, o objeto ou a ação.

**Antes**

> O protagonista enfrenta inúmeros desafios. O personagem principal precisa superar obstáculos. A figura central acaba por triunfar. O herói retorna para casa.

**Depois**

> O protagonista precisa superar muitos obstáculos. No fim, ele triunfa e volta para casa.

---

## Padrões de Estilo

### 13. Uso excessivo de travessão

Revise travessões que interrompem a leitura sem mudar o sentido. Preserve os que tenham função no texto.

**Antes**

> O termo foi popularizado principalmente pelas instituições — não pelo próprio povo. Você não colocaria "Brasil, América do Sul" no endereço — mas essa rotulagem incorreta persiste — inclusive em documentos oficiais.

**Depois**

> O termo foi popularizado principalmente pelas instituições, não pelo próprio povo. Você não colocaria "Brasil, América do Sul" no endereço, mas essa rotulagem incorreta persiste, inclusive em documentos oficiais.

---

### 14. Uso excessivo de negrito

Aplique negrito onde ele ajude o leitor a localizar informações. Preserve as definições de siglas quando forem úteis.

**Antes**

> **Prazo de inscrição:** 12 de maio. **As vagas serão preenchidas por ordem de inscrição.**

**Depois**

> **Prazo de inscrição:** 12 de maio. As vagas serão preenchidas por ordem de inscrição.

---

### 15. Listas com subtítulos em negrito

Transforme listas curtas em prosa quando os itens compuserem uma só ideia. Preserve os mecanismos e o alcance das mudanças.

**Antes**

> - **Interface:** A atualização melhorou a navegação.
> - **Desempenho:** O processamento ficou mais rápido com a otimização dos algoritmos.
> - **Segurança:** A criptografia de ponta a ponta foi reforçada.

**Depois**

> A atualização melhorou a navegação, acelerou o processamento ao otimizar os algoritmos e reforçou a criptografia de ponta a ponta.

---

### 16. Emojis decorativos

Retire emojis usados apenas como enfeite quando o registro pedir sobriedade.

**Antes**

> 🚀 O produto será lançado no terceiro trimestre.
> 💡 Os usuários preferem simplicidade.
> ✅ Próximo passo: agendar uma reunião de acompanhamento.

**Depois**

> O produto será lançado no terceiro trimestre. Os usuários preferem simplicidade. O próximo passo é agendar uma reunião de acompanhamento.

---

### 17. Title Case em títulos e headings

**Expressões para avaliar.** qualquer heading onde substantivos, adjetivos, verbos e advérbios estão com inicial maiúscula

Adote o padrão editorial do material. Em títulos comuns em português, maiúsculas na primeira palavra e nos nomes próprios costumam bastar.

**Antes**

> ## Negociações Estratégicas E Parcerias Globais

**Depois**

> ## Negociações estratégicas e parcerias globais

---

### 18. Aspas tipográficas (curvas) vs retas

Siga a convenção editorial do material. Preserve a grafia e a pontuação que façam parte de uma citação literal.

No exemplo abaixo, o restante do material usa aspas retas. Se o material usar aspas curvas de forma consistente, mantenha-as.

**Antes**

> No relatório, a seção aparece como “Cronograma”.

**Depois**

> No relatório, a seção aparece como "Cronograma".

---

### 19. Ganchos dramáticos e frases de revelação artificial

Corte frases que anunciam uma revelação e mantenha os fatos, o período e os limites informados.

**Antes**

> E é aqui que tudo muda: o modelo, treinado com dados de 2024, passou a estimar a procura com duas semanas de antecedência durante o piloto.

**Depois**

> O modelo foi treinado com dados de 2024. Durante o piloto, passou a estimar a procura com duas semanas de antecedência.

---

## Padrões de Comunicação

### 20. Rastros de conversa com chatbot

**Expressões para avaliar.** espero ter ajudado, claro!, com certeza!, você está absolutamente certo!, você gostaria de…, me avise, isso é um…

Retire as saudações e ofertas de ajuda incorporadas por engano ao material. Mantenha o conteúdo que já estiver no original.

**Antes**

> Claro, aqui vai o aviso: a recepção fecha às 18h. Quem chegar depois deve procurar a portaria. Se quiser que eu ajuste o texto, é só avisar.

**Depois**

> A recepção fecha às 18h. Quem chegar depois deve procurar a portaria.

---

### 21. Linguagem bajuladora

Corte elogios ao leitor que só atrasem a resposta.

**Antes**

> Ótima pergunta! Você está absolutamente certo, é um tema complexo. Sobre os fatores econômicos que mencionou, é um ponto muito válido.

**Depois**

> O tema é complexo, e os fatores econômicos que você mencionou são relevantes aqui.

---

### 22. Comentários sobre o assistente

Remova comentários sobre o assistente que não façam parte do texto. Preserve lacunas documentais, a atribuição e o grau de certeza.

**Antes**

> Com base nas informações disponíveis, a empresa parece ter sido fundada em algum momento dos anos 1990. A data exata ainda não foi confirmada.

**Depois**

> Pelas informações disponíveis, a empresa parece ter sido fundada na década de 1990. A data exata ainda não foi confirmada.

---

### 23. Conclusões genéricas e otimistas

Encerre com um fato que já esteja no texto, quando ele resumir o encaminhamento.

**Antes**

> A empresa planeja abrir mais duas unidades no interior de São Paulo no próximo ano. Tempos empolgantes estão por vir nessa jornada de excelência.

**Depois**

> A empresa planeja abrir mais duas unidades no interior de São Paulo no próximo ano.

---

### 24. Frases de preenchimento comuns em português

**Antes e depois**

- "Com o objetivo de alcançar isso" → "Para isso"
- "Devido ao fato de estar chovendo, adie a saída." → "Como está chovendo, adie a saída."
- "Neste momento" → "Agora"
- "No caso de precisar de ajuda" → "Se precisar de ajuda"
- "O sistema possui a capacidade de processar o arquivo." → "O sistema consegue processar o arquivo."
- "Vale destacar que os dados mostram" → "Os dados mostram"
- "De forma a garantir que" → "Para garantir que"
- "No sentido de promover" → "Para promover"
- "Tendo em vista que" → "Como" / "Já que"
- "Em virtude de" → "Por causa de" / "Por"

---

### 25. Qualificação excessiva

Retire qualificadores redundantes e preserve o grau de incerteza da afirmação.

**Antes**

> A política poderia possivelmente ter algum efeito sobre os resultados.

**Depois**

> A política poderia afetar os resultados.

---

## Conferência final

1. Compare a revisão com o original. Confira fatos, números, fontes, citações, condições, ressalvas e tom. Se uma frase revisada trouxer informação que o material não sustenta, retire o acréscimo.
2. Releia para verificar se a frase soa natural e se cada ajuste melhora a leitura. Mantenha repetições, listas e pontuação quando tiverem função.
3. Entregue o texto revisado. Se houver uma lacuna que afete a leitura ou a precisão, sinalize-a fora do texto.

## Exemplo completo

**Antes**

> Com o objetivo de tornar o trabalho mais eficiente, a atualização incluiu processamento em lote, atalhos de teclado e modo offline. Segundo o relatório do teste beta, 18 dos 25 participantes disseram ter concluído as tarefas mais rápido. O relatório ainda é preliminar e não mediu o tempo de execução.

**Depois**

> Para tornar o trabalho mais eficiente, a atualização incluiu processamento em lote, atalhos de teclado e modo offline. Segundo o relatório do teste beta, 18 dos 25 participantes disseram que terminaram as tarefas mais rápido. O relatório ainda é preliminar e não mediu o tempo de execução.

Os recursos, os números e as ressalvas já constavam do original. O relato dos participantes permanece atribuído ao relatório.

## Referência

A adaptação para português brasileiro usa como referência o guia editorial [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), mantido pelo WikiProject AI Cleanup.
