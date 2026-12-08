# Laboratório virtual de controle biológico

Simulações interativas de como agentes de biocontrole atuam contra fitopatógenos, baseadas em dados de ensaios publicados.

**Acesse:** https://elencardoso-coder.github.io/Lab-Virtual-Controle-Biologico/

---

## Sobre o projeto

O controle biológico de doenças de plantas acontece em escala microscópica, o que o torna difícil de visualizar e de explicar. Este laboratório virtual permite que o usuário monte um ensaio de **confronto direto (cultura pareada)**, acompanhe o crescimento das colônias dia a dia e veja, em um microscópio animado, como o agente de biocontrole interage com o patógeno.

Em vez de apenas informar que um microrganismo controla uma doença, a ferramenta mostra **como**, **em quais condições** e **com quais limitações** isso acontece.

**Público:** estudantes, produtores, pesquisadores e profissionais do agronegócio.

## Funcionalidades

- **Escolha do ensaio:** 4 fitopatógenos × 4 agentes de biocontrole = 16 combinações, com isolados de estudos publicados.
- **Placas de Petri simuladas:** placa controle e placa de confronto lado a lado, do dia 0 ao dia 7, com régua de medição do raio.
- **Resultado em tempo real:** porcentagem de inibição do crescimento radial, tabela de medições diárias e faixa de valores da literatura.
- **Microscópio animado:** hifa do agente enrolando a do patógeno (micoparasitismo) ou antibióticos atingindo a hifa (antibiose).
- **Explicação de cada par:** como ocorre a interação, o que observar na placa, resultados experimentais e links para os artigos.

## Organismos incluídos

| Fitopatógenos | Doença |
|---|---|
| *Sclerotinia sclerotiorum* | mofo-branco |
| *Rhizoctonia solani* | tombamento e podridões de raiz |
| *Fusarium oxysporum* | murcha de *Fusarium* |
| *Colletotrichum gloeosporioides* | antracnose |

| Agentes de biocontrole | Grupo | Mecanismo principal |
|---|---|---|
| *Trichoderma* spp. | fungo | micoparasitismo, antibiose e competição |
| *Bacillus* spp. | bactéria | antibiose por lipopeptídeos |
| *Clonostachys rosea* | fungo | micoparasitismo |
| *Streptomyces* spp. | actinobactéria | antibiose por antibióticos e enzimas |

## Base científica

Inibição do crescimento micelial em confronto direto, segundo a literatura (faixas compiladas de 39 resultados de ensaios in vitro):

| Patógeno | *Trichoderma* | *Bacillus* | *Clonostachys* | *Streptomyces* |
|---|---|---|---|---|
| *Sclerotinia* | 60–63% | 45–74% | ≈ 80% | 58–81% |
| *Rhizoctonia* | 44–71% | 57–83% | sem dado | 52–97% |
| *Fusarium* | 31–47% | 48–58% | 53%¹ | 34–60% |
| *Colletotrichum* | 74–100% | 49–62% | 11–35%² | 34–89% |

¹ Dado de *Fusarium graminearum*.
² Varia com a temperatura de incubação: 11% a 10 °C, 18% a 20 °C e 35% a 30 °C.

## Como a simulação funciona

A inibição é calculada pela fórmula usual dos ensaios de cultura pareada:

```
Inibição (%) = (C − T) ÷ C × 100
```

em que **C** é o raio da colônia do patógeno na placa controle e **T** é o raio na placa de confronto, medido na direção do agente.

O crescimento das colônias segue um modelo simples, ajustado para que, no dia 7, a inibição simulada seja igual ao valor relatado na literatura para o par e o isolado escolhidos:

- **Agentes fúngicos** (*Trichoderma*, *Clonostachys*): o patógeno para na linha de contato e o agente cresce sobre a colônia dele.
- **Agentes bacterianos** (*Bacillus*, *Streptomyces*): o patógeno desacelera antes do contato, formando um halo de inibição.

## Limitações

- A simulação é **didática**. A curva entre o dia 0 e o dia 7 é ilustrativa; apenas o valor final é ajustado aos dados publicados.
- Resultados in vitro variam com o isolado, o meio de cultura, a temperatura e o momento da leitura, e **não equivalem à eficiência no campo**.
- Para *Clonostachys* × *Rhizoctonia* não foi encontrado percentual publicado; o laboratório usa 50% apenas para ilustrar e avisa o usuário.
- Cores, formas e animações são esquemáticas.

## Como usar

**Online:** acesse o endereço do site no início desta página.

**No computador:** baixe o arquivo `index.html` e abra no navegador. Não é preciso instalar nada. A conexão com a internet só é usada para carregar as fontes.

## Estrutura do repositório

```
index.html   página completa do laboratório (HTML, CSS e JavaScript em um só arquivo)
README.md    esta apresentação
```

## Referências

**Sclerotinia sclerotiorum**
- Herrera-Rodriguez, G. et al. *Plants*, 15(1), 156. https://www.mdpi.com/2223-7747/15/1/156
- *International Journal of Molecular Sciences*, 26(1), 201. https://www.mdpi.com/1422-0067/26/1/201
- *B. subtilis* BS-2301. *Frontiers in Plant Science* (2024). https://doaj.org/article/6ee01cf21ff94ed2939e3fc8d22bb8d1
- Vinodkumar, S. et al. *Frontiers in Microbiology*, 8, 446 (2017). https://pmc.ncbi.nlm.nih.gov/articles/PMC5364326
- Venkatesan, S. et al. *Plants*, 12(1), 199 (2023). https://pmc.ncbi.nlm.nih.gov/articles/PMC9824872
- Sun, Z.-B. et al. *Scientific Reports*, 5, 18169 (2015). https://pmc.ncbi.nlm.nih.gov/articles/PMC4677357
- Kunova, A. et al. *BMC Microbiology*, 16, 272 (2016). https://pmc.ncbi.nlm.nih.gov/articles/PMC5103511

**Rhizoctonia solani**
- Nurhayati et al. *Jurnal Perlindungan Tanaman Indonesia* (UGM). https://journal.ugm.ac.id/jpti/article/download/65290/31796
- *T. harzianum* TUZ16. Dergipark. https://dergipark.org.tr/tr/download/article-file/4783513
- *T. virens*. https://pmc.ncbi.nlm.nih.gov/articles/PMC9495574
- *T. asperellum*. *Egyptian Journal of Biological Pest Control* (2023). https://ejbpc.springeropen.com/articles/10.1186/s41938-023-00729-5
- Naveena, S. et al. *Frontiers in Plant Science* (2025). https://www.frontiersin.org/articles/10.3389/fpls.2025.1554867/full
- *B. velezensis* BV01. *Microorganisms*, 11, 2627 (2023). https://www.mdpi.com/2076-2607/11/11/2627
- *Bionectria* (*Clonostachys*) sp. 6.21. Embrapa (2015). https://www.alice.cnptia.embrapa.br/alice/bitstream/doc/1030877/1/2015AP07.pdf
- *C. rosea* × *R. solani*. *Journal of Fungi*, 9(8), 818 (2023). https://pmc.ncbi.nlm.nih.gov/articles/PMC10455738
- *Streptomyces* M2A2. *Bragantia* (SciELO). https://scielo.br/j/brag/a/CTrL4fR6MVbYxDNc454DYhS/?lang=en
- *S. cellulosae* Actino 48. https://pmc.ncbi.nlm.nih.gov/articles/PMC11312809

**Fusarium**
- *Trichoderma* × *Fusarium*. https://pmc.ncbi.nlm.nih.gov/articles/PMC9574124
- *T. harzianum* × *F. oxysporum* f. sp. *passiflorae*. *Revista Facultad Nacional de Agronomía Medellín*. https://revistas.unal.edu.co/index.php/refame/article/download/24872/25404/87293
- *Trichoderma* × *F. oxysporum* f. sp. *lycopersici*. https://pmc.ncbi.nlm.nih.gov/articles/PMC6689972
- Devi, N. O. et al. *Egyptian Journal of Biological Pest Control* (2021). https://link.springer.com/content/pdf/10.1186/s41938-021-00499-y.pdf
- *B. amyloliquefaciens* FZB24 (2018). https://agris.fao.org/search/en/records/65df3bab4c5aef494fe1245f
- Assena, M. W. et al. *BMC Microbiology* (2024). https://pmc.ncbi.nlm.nih.gov/articles/PMC11212183
- Xue, A. G. et al. *Cereal Research Communications*, 36 (2008). https://link.springer.com/article/10.1556/CRC.36.2008.Suppl.B.62
- *C. rosea* × *F. graminearum*. https://pmc.ncbi.nlm.nih.gov/articles/PMC7496986

**Colletotrichum**
- Echeverri et al. *Revista UIS Ingenierías*. https://revistas.uis.edu.co/index.php/revistauisingenierias/article/download/8954/9927
- *T. atroviride* e *T. harzianum*. Unisda. https://e-jurnal.unisda.ac.id/index.php/agro/article/download/13076/4864
- Antracnose da manga. UAS Bangalore (2024). https://old.uasbangalore.edu.in/images/2024-3rd-Issue/32.pdf
- Isolado BL-59. *International Journal of Agricultural Technology*, 17(6) (2021). https://li04.tci-thaijo.org/index.php/IJAT/article/download/6328/852/38176
- Rungjindamai, N. *Journal of Plant Protection Research*, 56(3). https://journals.pan.pl/Content/102318/PDF/JPPR_56(3)_RC1_Rungjindamai.pdf
- Flores-Bazauri, W. et al. Atena Editora (2023). https://atenaeditora.com.br/catalogo/dowload-post/79110
- Bunkoed et al. NPRU (2025). https://publication.npru.ac.th/handle/123456789/2297
- Sripaen et al. NPRU (2025). https://publication.npru.ac.th/handle/123456789/2289
- Silva et al. *Microorganisms*, 13, 2713. https://www.mdpi.com/2076-2607/13/12/2713

## Autoria

**Élen Juliane Vasconcelos Cardoso Miranda**
Programa de Pós-Graduação em Fitopatologia · Universidade Federal de Lavras (UFLA)
Produto tecnológico da disciplina de Controle Biológico · Lavras, MG · dezembro de 2026

## Como citar

> Miranda, É. J. V. C. *Laboratório virtual de controle biológico*. Universidade Federal de Lavras, 2026. Disponível em: [https://github.com/elencardoso-coder/Lab-Virtual-Controle-Biologico].
