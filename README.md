# Pedro Andrade | Portfólio de Engenharia Mecânica
Projeto mecânico, simulação e ensaio. O estudo experimental da torre eólica é o ponto de partida; os demais casos demonstram aplicação computacional em decisões industriais.

**[Abrir site publicado](https://opdrin09.github.io/portfolio-engenharia-mecanica/)** · [Abrir índice local](index.html) · [Portfólio público em PDF, 19 páginas](pdf/Portfolio_publico.pdf)

## Projetos em ordem de evidência e aplicação

### C · Vibrações experimentais
**Ensaio acadêmico + previsão numérica.** Maior desvio entre as frequências calculadas e medidas dos modos 2–4, não usados no ajuste do ANSYS. Modelo físico ABS 1:100; ensaio livre–livre aproximado; FRFs e comparação de modos.

**Limite:** O quarto modo, a 484 Hz, está próximo de Nyquist (500 Hz). A torre com captador piezoelétrico ainda não foi ensaiada.

[Explorar estudo](casos/c-torre-eolica.html) · [Baixar relatório PDF](pdf/Caso_C.pdf)

### A · Garra de chaparia
**Estudo conceitual industrial.** Pico lateral calculado no cenário mais desfavorável da melhor manobra simulada (meta ±1 mm). Na condição nominal, a frenagem de 375 ms reduz o pico de 6,95 para 0,52 mm sem os 4,58 kg de reforço. A manobra de 380 ms teve o melhor resultado entre cenários, mas não atende à tolerância.

**Limite:** O estudo não comprova precisão de depósito nem segurança operacional. Próxima etapa: medir movimento da chapa, sucção e tempo de ciclo numa instalação real.

[Explorar estudo](casos/a-garra.html) · [Baixar relatório PDF](pdf/Caso_A.pdf)

### B · Triagem de cotações
**Demonstração com dados fictícios.** 22 pedidos com dados completos, 16 retidos para revisão. Um desenho tinha os quatro furos deslocados em 4 mm por centro, apesar de manter massa e área de corte.

**Limite:** Não houve validação em fluxo comercial real nem medição do tempo de conferência humana.

[Explorar estudo](casos/b-cotacoes.html) · [Baixar relatório PDF](pdf/Caso_B.pdf)

### D · Bombeamento e irrigação
**Verificação entre modelos.** Comparação SciPy e EPANET; diferença máxima de 0,008 L/s. Curvas comerciais de bombas, dimensionamento de diâmetro interno e cenários de energia.

**Limite:** Os programas compartilham premissas hidráulicas. Não é validação de campo; faltam rendimento real, NPSH e transientes.

[Explorar estudo](casos/d-bombeamento.html) · [Baixar relatório PDF](pdf/Caso_D.pdf)

### E · Climatização e controle solar
**Simulação térmica.** Pico sensível conjunto com controle solar a oeste (sem controle: 7,79 kW). Quatro simulações anuais EnergyPlus e dimensionamento preliminar da distribuição de ar.

**Limite:** Energia térmica sensível removida, não consumo elétrico. Carga latente, renovação de ar e ventilador precisam de seleção adicional.

[Explorar estudo](casos/e-climatizacao.html) · [Baixar relatório PDF](pdf/Caso_E.pdf)

## Contribuições, método e limites gerais

O caso C é trabalho acadêmico na UnB; o portfólio não reivindica autoria exclusiva. Os casos A, B, D e E são demonstrações técnicas, com apoio de ferramentas computacionais e IA na elaboração e apresentação; não são entregas de clientes. Cada página distingue ensaio, previsão, verificação e estudo conceitual, com as respectivas hipóteses e limites. Nada aqui implica licença para reutilização de materiais de terceiros, certificação de segurança ou autorização para executar projeto.

## Navegação e arquivos

- index.html: visão geral, links para os cinco estudos e os seis PDFs.
- casos/: páginas independentes e interativas; links diretos, navegação entre casos e retorno ao índice.
- pdf/: relatórios estáticos originais dos cinco casos e volume público.
- portfolio.css: navegação e resumo dos casos; desativados na impressão dos relatórios HTML.

O currículo, dados acadêmicos brutos e arquivos de trabalho privados não integram o site.
