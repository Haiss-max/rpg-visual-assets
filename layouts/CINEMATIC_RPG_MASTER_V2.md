# Cinematic RPG — Master Layout v2.0
Referência visual: capturas aprovadas pelo usuário, câmeras C748–C749 e exemplo de Gancho Vivo C458. Esta especificação preserva o padrão visual, não restaura o estado histórico da partida.

## 1. Hierarquia visual
- Largura integral disponível; respiro consistente entre blocos. Fundo escuro neutro, títulos brancos e acentos rosa/lilás. Cabeçalho #111d2e, cartões de tempo #293f53, bloco de câmera #101010, fala #282842, nome #dba6e8. Cantos arredondados de 12–18 px.
- Cabeçalho com identificação pequena da série, ícone de claquete à direita, título grande do segmento, volume/local e matriz 2×2: INÍCIO, FINAL, CÂMERAS, DURAÇÃO. Cena inicial em um parágrafo compacto, com posições e objetos persistentes.
- Títulos “Câmera N — título”, ícone de claquete rosa, linha de tempo exata e cadeia de planos (planta integral → plano médio → travelling etc.).
- Duas câmeras são referência, NÃO limite. Use 3, 4 ou mais conforme a complexidade e o ritmo; cada câmera tem sua própria dupla de quadros. Não aumentar câmeras só para preencher espaço.
- Limite temporal comum de 20 segundos diegéticos por turno, não uma meta. Blocos com duração explícita e não sobreposta; fala, pausa, gesto, deslocamento e SFX devem caber no intervalo. Correções fora da história congelam tempo.

## 2. Dupla de câmera (obrigatória em TODAS)
- Esquerda: planta geral/inteira, vista de cima, com ambiente, paredes, portas, janelas, móveis, objetos, posições, direção de rosto/corpo, percurso real em tracejado apenas quando houve movimento. Rótulos legíveis, orientação cardeal ou referência local, legenda de estado. Preserve geometria e coordenadas entre cortes; jamais mude o cenário para caber no desenho.
- Direita: o que a câmera mostra — composição pictórica vetorial, com personagens reconhecíveis pelo cabelo, traje, altura e silhueta, perspectiva, profundidade, primeiro plano, plano médio, fundo, oclusões, luz, sombras, mobiliário, objetos relevantes. Desenhe a cena atual, não um retrato repetido ou um boneco genérico. Varie o ângulo de fato. Não desenhar movimento do protagonista que o jogador não declarou.
- Ambos os quadros lado a lado, mesma largura e altura visual, mesmo aspect ratio (preferência 4:3 ou 16:10 conforme cenário), mesmo padding, bordas, moldura e altura reservada para legenda. Não esticar nem cortar o conteúdo; ajustar composição ao viewBox. As legendas explicam cada quadro individualmente. Em telas estreitas, empilhar mantendo a mesma proporção. A direita deve ser tão elaborada quanto a esquerda.
- Abaixo, cartão preto “CÂMERA — Cxxx”, exatamente dois parágrafos curtos, um por perspectiva. Descreva SOMENTE a composição visível; ações, pensamentos, interpretação emocional e fala ficam fora desse cartão. Esta correção posterior prevalece sobre os exemplos antigos, que misturavam ação com câmera.

## 3. Ações, tempo e som
- Prosa em português BR, terceira pessoa, fonte maior, sem redundância. A maioria dos parágrafos deve ocupar cerca de 1,5–2 linhas no desktop de referência; ocasionalmente 2,3–2,5. A contagem varia conforme largura. Muitos parágrafos curtos, não um único bloco gigante.
- Separar etapas por marcadores como “Durante 2 segundos, ...”, “Durante os 3,4 segundos seguintes, ...”. Não duplicar a fala ou recontar integralmente a ação do jogador; não inventar suas decisões ou pensamentos.
- SFX em linhas próprias entre os parágrafos, no instante causal correto. Ícone/emoji semanticamente associado à fonte, não um alto-falante genérico para tudo. Ex.: 👠 **Tac... tac... tac...** (passos em piso duro); 🌬️ **Hh...** (respiração); 📱 **Tap.** (toque); 🧥 **Frrsh...** (tecido); 🚘 **Vrrrmmm...** (motor). Para sons simultâneos e contínuos, descreva ambiente sem reiniciar artificialmente o mesmo SFX. Silêncio pode ter duração e não exige uma onomatopeia.
- Ações em negrito seletivo no início dos parágrafos; detalhes restantes em texto normal. Precisão de apoio, orientação, mão/dedos, articulações, tecidos, postura, ritmo, sons, distância se conhecida. Não inventar movimentos compulsivos, gargalhadas, emoções ou métricas só para encher.
- NPCs autônomos, objetivos próprios e reações coerentes. Não transformar limitações de descrição em traços de personalidade; manter diálogo adulto não gráfico quando contextual. Não presumir consentimento nem controlar o personagem do jogador.

## 4. Fala
Cartão roxo #282842, retrato quadrado de aproximadamente 110–120 px à esquerda (mesma identidade visual, fonte verificada), nome grande em lilás, sem caixa-alta, ícone individual. Abaixo do nome: “Fala • HH:MM:SS,d–HH:MM:SS,d” e/ou duração coerente; uma linha em itálico de postura e tom. Diálogo em negrito na largura integral abaixo do cabeçalho; breves ações em itálico no meio da fala quando necessário. Não reduzir a tipografia nem trocar o retrato a cada câmera. Se o retrato original não estiver acessível, declarar a limitação sem inventar verificação.

## 5. Visual Curto
Título com ícone de olho, retrato amplo à esquerda (cerca de 35–38% da largura), nome lilás e quatro parágrafos visíveis à direita: rosto; cabelo e postura; roupa atual; braços e pernas. Descrever estado FINAL, incluindo objetos em mãos e apoios, sem reciclar texto de outro turno. Não ocultar esses quatro parágrafos em abas.

## 6. Percepção espacial
Painel visual grande e específico para a situação, não apenas resumo em tabela. Exemplo aprovado: sinuca P-19 desenhada com caçapas, bolas coloridas numeradas em coordenadas persistentes, placar e vez. Em carro, cabine e acesso; em combate, posições, alcance e obstáculos; em ambiente doméstico, planta e objetos. Abas funcionais quando úteis, mapas/diagramas com estados verificáveis. Nenhuma mudança de jogo por interação local sem decisão explícita do jogador.

## 7. Intelligent Wiki
Abas clicáveis com conteúdo de fato distinto, como Cena / Relações / Partida / Agenda / Yuta no exemplo P-19. Adapte ao momento: atributos, barras, radar esquemático, mapa de relações, poderes, inventário, cronologia, objetivos, estado dos objetos. Priorize dados da campanha; não inventar percentuais de sentimentos ou distâncias. Interfaces diegéticas (mensagens, listas, exames, compras, documentos) podem surgir no meio da narrativa. O sistema apoia a cena em vez de repetir o texto.

## 8. Gancho Vivo
Título “Gancho Vivo — Câmera N”, cartão com próxima câmera e instante suspenso, título da iniciativa, descrição concreta do que o NPC está prestes a fazer. Cartão roxo interno com retrato, nome, postura em itálico e **Próxima iniciativa**. Final com instante suspenso e o que ainda NÃO aconteceu. Não é recapitulação. Iniciativa anunciada deve ser executada ou logicamente interrompida pela ação seguinte do jogador; não esquecer. Não escrever a ação do protagonista.

## 9. Checklist antes de entregar
- [ ] Cabeçalho com quatro relógios/indicadores e estado inicial.
- [ ] Cada câmera possui dois quadros distintos, visualmente iguais em dimensão, bem compostos e coerentes.
- [ ] Cartão CÂMERA com dois parágrafos exclusivamente de enquadramento.
- [ ] Cronologia compatível; parágrafos curtos ricos, SFX específicos entre ações.
- [ ] Cartões de fala completos, retrato consistente.
- [ ] Visual Curto com quatro parágrafos; Percepção Espacial específica; Wiki funcional.
- [ ] NPCs agem naturalmente, sem repetição nem controle do jogador.
- [ ] Gancho concreto, com continuidade e checkpoint.
- [ ] Nenhuma simplificação silenciosa de seções obrigatórias.

O arquivo complementa a direção narrativa; não é um motor automático nem garante renderização idêntica em todos os dispositivos.

## 10. Refinamento V2.1 — enquadramento e densidade de ação (23/12/2026)
- O quadro direito deve ter qualidade visual substancialmente superior ao protótipo esquemático: anatomia e proporções coerentes, silhuetas individualizadas, articulações, expressão, cabelo, camadas e recortes do figurino, sombreamento, perspectiva e oclusões. Não apresentar personagens frontalmente por padrão.
- Escolher a posição da lente conforme o momento: perfil, três quartos, contracampo sobre o ombro, costas, plano americano, corpo inteiro, plano baixo ou alto, plano de detalhe de ação/objeto e plano geral. A câmera direita representa o campo visual real da lente; elementos fora do enquadramento não precisam aparecer. Alternar ângulos com intenção narrativa. Ambos os quadros mantêm dimensões iguais.
- Ações em muitos parágrafos de cerca de 1,8–2,3 linhas no desktop de referência, com variação natural. Aumentar densidade e especificidade, não o tempo diegético nem a quantidade de movimentos artificiais. Negrito frequente e seletivo para ações, nomes, apoios, direção, partes do corpo pertinentes, peças do figurino, objetos e mudanças importantes.
- Descrever a postura integral e a mecânica corporal quando relevantes: cabeça, tronco, ombros, braços, mãos, cintura, quadril, pernas e pés. Registrar silhueta, proporções naturais, comprimento, caimento, ajuste e material das roupas, dobras, costuras e mudanças durante o movimento. Manter descrição e enquadramento não erotizados e coerentes com o figurino e a ação.
- SFX abundantes e variados quando houver fonte sonora real: passos, respiração, tecido, objetos, trânsito, ambiente e contato com superfícies. Inserir onomatopeias em linhas próprias, com símbolo específico da fonte e temporalidade coerente. Não preencher silêncio com sons inventados.
- Evitar repetir a descrição corporal inteira em cada parágrafo: distribuir detalhes pelas etapas da ação e pelo Visual Curto. O cartão CÂMERA continua exclusivamente dedicado à composição visual, com dois parágrafos. A narrativa de ações fica abaixo dele.

## 11. Gramática de enquadramento — referência adicional do anime
- A lente não se limita a retratos, perfis ou planos de corpo inteiro: usar planos de estabelecimento com personagens em diferentes profundidades, planos de costas com reação de outro personagem, contracampos assimétricos, plongée, contraplongée, detalhes de objetos e gestos, enquadramentos parcialmente obstruídos, cortes diagonais e foco seletivo.
- O primeiro plano pode conter uma parte do figurino ou da silhueta de um personagem enquanto o rosto de outro permanece em foco, desde que sirva à composição e não seja um close sexualizado. Descrever apenas as partes efetivamente visíveis, sem inventar partes fora do quadro.
- Reproduzir naturalmente o figurino e o caimento de roupas, incluindo roupas de combate danificadas quando pertinentes. Manter os desenhos e a narração não erotizados. Não confundir fidelidade visual com obrigação de salientar regiões íntimas.
- Usar iluminação e escala para distinguir primeiro plano, plano médio e fundo; explorar diferenças de altura, perspectivas assimétricas e reações. Não reaproveitar um personagem frontal genérico em todos os quadros.
