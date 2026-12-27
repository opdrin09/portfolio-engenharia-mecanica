# Pedro Andrade | Portfólio de Engenharia Mecânica
Projeto mecânico, simulação e ensaio. O estudo experimental da torre eólica é o ponto de partida; os demais casos demonstram aplicação computacional em decisões industriais.

**[Abrir site publicado](https://opdrin09.github.io/portfolio-engenharia-mecanica/)** · [Abrir índice local](index.html) · [Portfólio público em PDF, 19 páginas](pdf/Portfolio_publico.pdf)

## Projetos em ordem de evidência e aplicação

### C · Vibrações experimentais
**Ensaio acadêmico e previsão numérica.** O maior desvio absoluto de frequência nos três modos não usados para ajustar o modelo ANSYS foi de 1,06%. Ajustei o módulo equivalente da torre de ABS em escala 1:100 pela primeira frequência natural. Usei as outras três para conferir a previsão.

O quarto modo, a 484 Hz, está próximo de Nyquist (500 Hz). A torre com captador piezoelétrico ainda não foi ensaiada.

[Explorar estudo](casos/c-torre-eolica.html) · [Baixar relatório PDF](pdf/Caso_C.pdf)

### A · Garra de chaparia
**Estudo conceitual industrial.** O pico lateral no pior cenário da manobra de 380 ms foi de 1,08 mm, acima da meta de ±1 mm. Na condição nominal, antecipar a frenagem para 375 ms reduz o pico de 6,95 para 0,52 mm sem acrescentar os 4,58 kg de reforço. Entre 151 manobras simuladas, a de 380 ms minimizou o pior pico.

Para verificar a precisão de depósito, ainda é necessário medir a posição da chapa, a sucção e o tempo de ciclo.

[Explorar estudo](casos/a-garra.html) · [Baixar relatório PDF](pdf/Caso_A.pdf)

### B · Triagem de cotações
**Demonstração com dados fictícios.** Dos 38 pedidos fictícios, 16 exigiram revisão e 22 tinham os dados completos. A mudança de 4 mm no centro de cada furo tornou uma placa incompatível com o motor de referência, embora sua massa e área de corte permanecessem iguais.

A comparação com a conferência manual de pedidos reais ainda não foi realizada.

[Explorar estudo](casos/b-cotacoes.html) · [Baixar relatório PDF](pdf/Caso_B.pdf)

### D · Bombeamento e irrigação
**Verificação entre modelos.** A diferença máxima entre as vazões calculadas pelo SciPy e pelo EPANET foi de 0,008 L/s. Para irrigar 8 ha, a alteração do diâmetro interno de 140 para 160 mm elevou a vazão da bomba F 50/200B de 13,11 para 15,83 L/s. A demanda é de 14,73 L/s.

A concordância verifica a implementação das mesmas premissas hidráulicas. A seleção final depende do rendimento real, NPSH e transientes.

[Explorar estudo](casos/d-bombeamento.html) · [Baixar relatório PDF](pdf/Caso_D.pdf)

### E · Climatização e controle solar
**Simulação térmica.** O pico sensível simultâneo das duas salas caiu de 7,79 para 6,24 kW ao tratar o vidro oeste. Nas quatro simulações anuais no EnergyPlus, o vidro leste reduziu mais a energia sensível anual, enquanto o oeste reduziu mais o pico.

A análise não inclui consumo elétrico nem dimensionamento completo: faltam carga latente, renovação de ar e seleção do ventilador.

[Explorar estudo](casos/e-climatizacao.html) · [Baixar relatório PDF](pdf/Caso_E.pdf)

## Contribuições, método e limites gerais

O caso C é trabalho acadêmico na UnB; o portfólio não reivindica autoria exclusiva. Os casos A, B, D e E são demonstrações técnicas, com apoio de ferramentas computacionais e IA na elaboração e apresentação; não são entregas de clientes. Cada página distingue ensaio, previsão, verificação e estudo conceitual, com as respectivas hipóteses e limites. Nada aqui implica licença para reutilização de materiais de terceiros, certificação de segurança ou autorização para executar projeto.

## Navegação e arquivos

- index.html: visão geral, links para os cinco estudos e os seis PDFs.
- casos/: páginas independentes e interativas; links diretos, navegação entre casos e retorno ao índice.
- pdf/: relatórios estáticos originais dos cinco casos e volume público.
- portfolio.css: navegação e resumo dos casos; desativados na impressão dos relatórios HTML.

O currículo, dados acadêmicos brutos e arquivos de trabalho privados não integram o site.
