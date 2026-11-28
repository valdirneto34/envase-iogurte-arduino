# 🥛 Envase Automatizado de Iogurte com Arduino

Protótipo de envase automatizado de iogurte, de baixo custo, desenvolvido como Trabalho de Conclusão de Curso (TCC) do **Bacharelado em Sistemas de Informação** do **Instituto Federal de Minas Gerais (IFMG) — Campus São João Evangelista**, aprovado em 11/11/2026.

O equipamento identifica o recipiente pela tara (200 g, 500 g ou 1000 g), aciona uma bomba de diafragma e interrompe o enchimento ao atingir o peso-alvo. O objetivo é reduzir o sobrepeso (*giveaway*) e a manipulação direta do produto no envase manual da Agroindústria do IFMG-SJE.

* **Título do TCC:** Automação do processo de envase de iogurte para a mitigação de perdas produtivas utilizando um protótipo robótico baseado na plataforma Arduino e análise de decisões: estudo de caso no IFMG-SJE
* **Orientador:** Prof. Me. Fernando Henriques Mafra
* **Coorientador:** Prof. Dr. David Lerma Ledezma

> [!IMPORTANT]
> Este é um repositório de **apresentação** do projeto: reúne vídeo, fotos, diagramas, resultados e o TCC completo. O **código-fonte (firmware) não está disponível**, em vista de um futuro pedido de patente. **Todos os direitos reservados** (veja a seção *Direitos Autorais*, no final).

---

## 🎬 Vídeo

<p align="center">
    <a href="https://youtube.com/shorts/gS6dD07IaII">
        <img src="imagens/miniatura-video.jpg" width="700" alt="Miniatura do vídeo: protótipo de envase automatizado de iogurte com Arduino, ciclo de teste com o pote de 200 g. Clique para assistir no YouTube">
    </a>
</p>

Um ciclo de teste completo com o pote de 200 g. Clique na imagem para assistir no YouTube ou veja o vídeo incorporado na página do projeto:

👉 [Acessar a página do projeto](https://valdirneto34.github.io/envase-iogurte-arduino/)

---

## ✨ Funcionalidades

* **Identificação automática do recipiente:** a célula de carga lê a tara do pote vazio, e o sistema define o peso-alvo do tamanho correspondente (200 g, 500 g ou 1000 g), sem ajustes do operador entre um recipiente e outro.
* **Enchimento até o peso-alvo:** um módulo relé liga a bomba de diafragma, e o programa desliga o relé quando a leitura atinge o alvo.
* **Estabilização da leitura:** antes de iniciar, o sistema aguarda uma leitura estável do recipiente.
* **Parada de emergência (com base na NR-12):** uma botoeira ligada a uma interrupção externa desliga a bomba a qualquer momento; o sistema só volta a operar depois do botão de *reset*.
* **Recuperação de estado:** quando um envase é interrompido, o sistema grava um registro na EEPROM (memória não volátil); com o recipiente na balança, ele retoma o envase ou cancela o registro.
* **Proteções durante o enchimento:** limite de tempo de envase e detecção de pote removido.
* **Interface com o operador:** *display* LCD 16x2 com o peso, o alvo e as mensagens de estado (aguardando recipiente, pote não vazio, peso desconhecido, recipiente cheio, emergência etc.) e LEDs vermelho, amarelo e verde.

---

## 🔧 Hardware e Tecnologias

| Componente | Especificação |
|---|---|
| Microcontrolador | Arduino UNO; lógica de 5 V; alimentação de 9 V / 1 A (nominal) |
| Célula de carga | Capacidade de 5 kg; sensibilidade de 1,0 mV/V ± 0,15 mV/V |
| Módulo HX711 | Conversor analógico-digital de 24 bits; ganho de 128 |
| *Display* | LCD 16x2 com interface I2C (endereço 0x27) |
| Módulo relé | 2 canais com optoacoplador (1 canal utilizado); 5 V; aciona em `LOW` |
| Bomba de diafragma | 12 V CC; corrente nominal de 2,5 A; 110 PSI; vazão nominal de 240 L/h |
| Proteções | Diodo *flyback* 6A10 em paralelo com a bomba; filtro RC (10 kΩ e 100 nF) nas botoeiras |
| Sinalização | LEDs vermelho, amarelo e verde, com resistores de 1 kΩ |
| Alimentação | Três fontes independentes (12 V da bomba, 9 V do Arduino UNO e 5 V da bobina do relé), sem GND comum |

* **Firmware:** C++, desenvolvido na Arduino IDE (não disponibilizado).
* **Análise de decisão:** método TOPSIS (*Technique for Order of Preference by Similarity to Ideal Solution*), calculado em planilha eletrônica.
* **Custo dos componentes:** R$ 189,81. O valor não inclui estrutura de suporte, fonte de alimentação, mangueiras, fios, conectores nem mão de obra.

---

## 📊 Resultados

O autor testou o protótipo em **50 ciclos por tamanho de recipiente** (150 no total) e comparou os resultados com os dados do envase manual da Agroindústria do IFMG-SJE.

### Sobrepeso (*giveaway*) médio

| Recipiente | Envase manual (N = 10) | Protótipo (N = 50) | Redução média |
|---|---|---|---|
| 200 g | 16,8 g (de 10 a 22 g) | 1,62 g (de 0 a 4 g) | ≈ 90% |
| 500 g | 35,0 g (de 28 a 42 g) | 1,62 g (de 0 a 4 g) | ≈ 95% |
| 1000 g | sem dado manual | 1,34 g (de 0 a 3 g) | — |

### Tempo de ciclo e produtividade estimada

| Recipiente | Ciclo manual | Ciclo do protótipo | Manual (unidades/h) | Protótipo (unidades/h) |
|---|---|---|---|---|
| 200 g | 10,36 s | 9 s | 347 | 400 |
| 500 g | 11,81 s | 15,7 s | 305 | 229 |
| 1000 g | 14,23 s | 27,2 s | 253 | 132 |

A produtividade aumentou apenas com o recipiente de 200 g. Nos de 500 g e 1000 g, a vazão da bomba limitou o desempenho. O tempo de ciclo do protótipo soma o tempo de envase e um tempo de troca de 4 s, adotado como referência.

### Análise de decisão (TOPSIS)

O TOPSIS ordenou os três tamanhos de recipiente do protótipo segundo quatro critérios: tempo de envase, tempo de ciclo, produção horária e eficiência em relação ao envase manual.

| Posição | Recipiente | Coeficiente de proximidade (Ci) |
|---|---|---|
| 1º | 200 g | 1,000 |
| 2º | 500 g | 0,529 |
| 3º | 1000 g | 0,000 |

O ranqueamento compara os tamanhos de recipiente entre si; ele não compara o envase manual com o automatizado. Na análise de sensibilidade, a ordem se manteve em todas as variações de pesos testadas.

### ⚠️ Limitações

* Os cenários manual e automatizado usaram balanças, recipientes e condições diferentes; por isso, a comparação é descritiva.
* A própria célula de carga do protótipo mediu o excedente, sem balança independente: os valores mostram a repetibilidade do equipamento, e não a exatidão absoluta da pesagem.
* O estudo não avaliou a oxigenação do produto, a qualidade microbiológica nem o retorno econômico.

---

## 📸 Fotos do Protótipo

<p align="center">
    <strong>Face frontal do protótipo em funcionamento</strong><br>
    <img src="imagens/prototipo-frontal-numerado.jpg" width="450" alt="Face frontal do protótipo, com os componentes numerados de 1 a 4">
</p>

1. *Display* LCD.
2. LEDs de estado, com o vermelho aceso.
3. Suporte dos recipientes, sob o qual fica a célula de carga.
4. Componentes eletrônicos, fora da estrutura.

<p align="center">
    <strong>Vista traseira do protótipo</strong><br>
    <img src="imagens/prototipo-traseira-numerado.jpg" width="700" alt="Vista traseira do protótipo, com os módulos numerados de 1 a 5">
</p>

1. Arduino UNO.
2. Módulo relé de 2 canais.
3. Módulo HX711.
4. *Protoboard* com as botoeiras.
5. Bomba de diafragma.

---

## 🔌 Diagrama de Ligação

<p align="center">
    <img src="imagens/diagrama-de-ligacao.svg" width="700" alt="Diagrama de ligação do protótipo: célula de carga, HX711, display, LEDs, relé, bomba, fontes e botoeiras ligados ao Arduino UNO">
</p>

<details>
<summary><strong>Conexões do Arduino UNO</strong></summary>

| Componente | Pino / interface | Observação |
|---|---|---|
| HX711 | DOUT: D6; CLK: D7 | Leitura da célula de carga |
| *Display* LCD 16x2 I2C | SDA: A4; SCL: A5 | Endereço I2C 0x27 |
| Módulo relé | Sinal: D12 | Aciona com nível `LOW`; alimentação da bomba no terminal COM (comum) e bomba no terminal NA (normalmente aberto) |
| LED vermelho / amarelo / verde | D8 / D9 / D10 | Resistor de 1 kΩ (±5%) em série |
| Botoeira de emergência | D3 (interrupção externa) | `INPUT_PULLUP`; filtro RC (10 kΩ e 100 nF); aciona em nível `LOW` |
| Botoeira de *reset* | D2 (interrupção externa) | `INPUT_PULLUP`; filtro RC (10 kΩ e 100 nF); aciona em nível `LOW` |

</details>

---

## 🧭 Fluxogramas do Firmware

<details>
<summary><strong>Parte 1: laço principal</strong></summary>
<p align="center">
    <img src="imagens/fluxograma-laco-principal.svg" width="700" alt="Fluxograma do laço principal do firmware">
</p>
</details>

<details>
<summary><strong>Parte 2: rotina ENCHER e interrupções</strong></summary>
<p align="center">
    <img src="imagens/fluxograma-encher-e-interrupcoes.svg" width="700" alt="Fluxograma da rotina ENCHER e das rotinas de interrupção">
</p>
</details>

---

## 📄 Trabalho Completo

👉 [TCC completo em PDF](documentos/TCC_Valdir_de_Souza_Carvalho_Neto.pdf) (98 folhas, com folha de aprovação assinada e ficha catalográfica)

### Como citar (ABNT)

> CARVALHO NETO, Valdir de Souza. **Automação do processo de envase de iogurte para a mitigação de perdas produtivas utilizando um protótipo robótico baseado na plataforma Arduino e análise de decisões**: estudo de caso no IFMG-SJE. 2026. 98 f. Trabalho de Conclusão de Curso (Bacharelado em Sistemas de Informação) – Instituto Federal de Educação, Ciência e Tecnologia de Minas Gerais, Campus São João Evangelista, São João Evangelista, 2026.

---

## ⚖️ Direitos Autorais

© 2026 Valdir de Souza Carvalho Neto. **Todos os direitos reservados.**

Este repositório não possui licença de uso. Os textos, as fotos, os diagramas, os fluxogramas, o vídeo e o TCC não podem ser copiados, modificados ou redistribuídos sem autorização do autor. Citações com indicação da fonte (veja *Como citar*) são bem-vindas. O código-fonte do firmware não está disponível.

Por ser público, o repositório pode ser visualizado e copiado (*fork*) dentro do GitHub, conforme os Termos de Serviço da plataforma; nenhum outro direito é concedido.

---

## 👨‍💻 Autor

**Valdir de Souza Carvalho Neto**  
Bacharelado em Sistemas de Informação — IFMG Campus São João Evangelista.

* 💼 [LinkedIn](https://www.linkedin.com/in/valdir--neto/)
* 🎓 [Currículo Lattes](http://lattes.cnpq.br/9424007116441405)
* 🔗 [Todos os meus links](https://valdirneto34.github.io/Projeto-Social/)
