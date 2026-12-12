# 🌊🤿 Expedição 7 Mares — Operação ROV

Jogo educativo interativo desenvolvido como atividade extensionista do curso de **Bacharelado em Engenharia de Computação**, vinculado ao **Programa de Ação e Difusão Cultural**[cite: 14, 16].

**Autora:** Beatriz Soutilha Paula[cite: 16]  
**Local e Data:** Rio de Janeiro, Dezembro de 2026[cite: 16]  
**Versão:** 2.1

---

## 1. Sobre o Projeto

**Expedição 7 Mares: Operação ROV** é uma aplicação web responsiva (arquivo único em HTML5, CSS3 e JavaScript puro, sem dependências externas) criada para democratizar o acesso à **Cultura Oceânica**, à **biodiversidade marinha** e à preservação do **Patrimônio Histórico Náutico**[cite: 20].

Assumindo o papel de piloto de um veículo submarino remotamente operado (ROV), o jogador precisa catalogar achados científicos e históricos que descem pelo sonar em quatro raias, ao mesmo tempo em que protege os ecossistemas e sítios submersos contra resíduos poluentes[cite: 20].

### Objetivos de Desenvolvimento Sustentável (ODS)
* **ODS 11 (Meta 11.4):** Salvaguarda e valorização do patrimônio cultural e natural subaquático[cite: 14].
* **ODS 14 (Metas 14.1 e 14.2):** Prevenção e redução da poluição marinha e difusão da cultura oceânica[cite: 14].
* **ODS 4 (Meta 4.7):** Educação para o desenvolvimento sustentável e apreciação do patrimônio cultural[cite: 14].

---

## 2. Mecânica e Jogabilidade

### Estações de Classificação (29 Achados)
* ☀️ **Superfície (0–200 m):** Espécies da zona iluminada (ex.: tartaruga-verde, baleia-jubarte, golfinho-rotador, fitoplâncton)[cite: 20].
* 🌗 **Zona Crepuscular (200–1.000 m):** Fauna adaptada à penumbra e migração vertical (ex.: lula bioluminescente *Taningia danae*, peixe-lanterna, *Macropinna microstoma*)[cite: 20].
* 🌑 **Zona Abissal (1.000 m +):** Espécies de grandes profundidades (ex.: quimera abissal, polvo-dumbo, peixe-diabo-negro, verme-tubular)[cite: 20].
* ⚓ **Patrimônio Náutico:** Artefatos históricos e arqueológicos (ex.: âncora histórica, astrolábio náutico, ânfora antiga, sino de navio, bússola e cartas náuticas)[cite: 20].

*(Nota: as faixas de profundidade foram simplificadas para fins lúdicos e educativos)[cite: 20].*

### Desafios, Bônus e Progressão
* **Resíduos Contaminantes (5 tipos):** Redes-fantasma, sacolas, garrafas plásticas, copos descartáveis e barris de óleo devem ser recolhidos com um toque rápido antes que atinjam as estações e drenem a bateria do ROV[cite: 20].
* **Itens de Bônus:** 📡 **Pulso Sonar** (ativa câmera lenta por 6 segundos) e 🔋 **Bateria Extra** (recarrega 25% da energia)[cite: 20].
* **Sistema de Combo e Títulos:** Acertos consecutivos elevam o multiplicador até **x5**, desbloqueando 5 patentes de progressão (de *Tripulação Novata* a *Lenda dos 7 Mares*)[cite: 20].
* **Aprendizado Contínuo:** Feedback explicativo imediato em caso de erro e banco com **18 curiosidades reais ("Você Sabia?")** sem repetição ao final de cada partida[cite: 20].

---

## 3. Controles e Acessibilidade

* **Dispositivos Móveis (Touch):** Arraste os achados até a estação correspondente; toque rapidamente nos resíduos e bônus. Enquanto uma carta é arrastada, a queda das demais reduz em 50% para facilitar a precisão no toque[cite: 20].
* **Computador (Mouse e Teclado):**
  * `←` / `→` ou `A` / `D`: Move o item selecionado entre as raias[cite: 20].
  * `1` a `4`: Envia diretamente para a estação correspondente[cite: 20].
  * `↓` ou `S`: Acelera a descida do item[cite: 20].
  * `Espaço`: Recolhe resíduos ou ativa bônus em foco[cite: 20].
  * `↑` ou `Tab`: Alterna o item em foco[cite: 20].
  * `ESC` ou `P`: Pausa/retoma o jogo | `M`: Ativa/silencia o áudio | `Enter`: Inicia ou reinicia[cite: 20].

---

## 4. Arquitetura Técnica

* **Single-File Web App (`7ROV.html`):** Desenvolvido sem bibliotecas ou assets externos, garantindo execução instantânea e offline em qualquer navegador moderno[cite: 20].
* **Renderização em `<canvas>`:** Efeitos visuais procedurais de raios de luz solar, neve marinha, bolhas, partículas bioluminescentes e ondas de sonar[cite: 20].
* **Áudio Procedural (`Web Audio API`):** Toda a trilha sonora ambiente (drone grave, pings de sonar e melodia pentatônica responsiva ao tempo restante) e os efeitos sonoros são sintetizados em tempo real via código JavaScript[cite: 20].
* **Persistência Local (`localStorage`):** Armazenamento de recordes por nível de dificuldade (Fácil, Médio e Difícil), controle de tutorial inicial e histórico de curiosidades exibidas[cite: 20].

---

## 5. Como Executar

1. Baixe o arquivo `7ROV.html` deste repositório e abra-o em qualquer navegador (Chrome, Edge, Safari ou Firefox) no celular ou computador[cite: 20].
2. Ou acesse diretamente pela versão hospedada no **GitHub Pages** *(adicione aqui o link após publicar)*.
