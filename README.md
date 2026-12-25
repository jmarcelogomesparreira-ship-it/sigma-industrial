# SIGMA Industrial

A usina inteira em 3D, no navegador. Siga a cana do caminhão até o etanol, entre em cada área e veja, em R$ por hora, o que acontece quando um equipamento para.

**Abrir:** https://jmarcelogomesparreira-ship-it.github.io/sigma-industrial/

![Planta da usina à noite](docs/planta-noite.jpg)

## O que dá para fazer

- **Siga a cana:** um filme de menos de um minuto em que a câmera acompanha a cana do canavial ao tanque de etanol, com os números ao vivo na legenda.
- **Entrar nas áreas:** clique na moenda, na caldeira ou nas dornas. A câmera voa até lá, as paredes ficam transparentes e os números aparecem grudados no equipamento.
- **E se parar?:** quebre a moenda, apague a caldeira, contamine uma dorna ou faça chover. O painel mostra o dominó na usina, quanto ela deixa de faturar por hora e quanto custa a parada inteira.
- **Turno, Dia e Safra:** os indicadores mudam entre o valor de agora, a média do dia e a média da safra.
- **Hora da cena:** arraste o controle do sol e veja a usina amanhecer, entardecer e acender à noite. Sem mexer, ela segue o relógio.
- **Modo TV:** as telas giram sozinhas, para deixar numa televisão.

![E se parar?](docs/e-se-parar.jpg)

![Dentro da moenda](docs/dentro-moenda.jpg)

## As telas

Planta, Moenda, Caldeira e energia, Fábrica de açúcar, Fermentação, Destilaria, Laboratório, Perdas e subprodutos, Manutenção, Pessoas e turnos, Segurança.

![No celular](docs/celular.jpg)

## Origem do dado

Cada indicador mostra de onde vem o valor:

- **Online:** instrumento de campo. Atualiza a cada 2 s.
- **Laboratório:** análise de amostra. O valor fica parado até sair o próximo resultado e mostra a hora da análise, o analista e quando sai a próxima.
- **Calculado:** obtido a partir de outras variáveis (balanço).

O formulário **Lançar análise**, na aba Laboratório, registra um resultado. O valor entra na hora no painel, nos alarmes e no cálculo de perdas.

## Como a conta do "E se parar?" é feita

- Uma parada é uma sequência de acontecimentos no tempo. Os pulmões da usina (pátio, tanque de xarope, dornas, dorna volante e bagaço) seguram as áreas seguintes por algumas horas.
- O valor por hora é o açúcar, o etanol e a energia que deixam de sair naquele momento. O total soma a parada e a retomada, que volta aos poucos.
- Preços de referência simulados: açúcar R$ 125 por saca, etanol R$ 2,85 por litro, energia R$ 250 por MWh na venda e R$ 450 na compra.
- É um modelo simplificado, para mostrar o efeito em cadeia. Não substitui o balanço de massa e energia de uma usina de verdade.

## Dados

Tudo é simulado: usina, pessoas, fornecedores e valores são fictícios.

## Rodar no seu computador

Abra o `index.html` no navegador, com internet (as bibliotecas e as fontes vêm da rede). Não precisa instalar nada.

Alguns atalhos de endereço: `?semfilme` abre direto na planta, `?filme` toca o filme de novo, `?tv` liga o modo TV, `?q=leve` usa o 3D mais leve.

## Feito com

HTML, CSS e JavaScript puros, num arquivo só, e [Three.js](https://threejs.org) (licença MIT) para o 3D. A versão de novembro de 2026 está guardada no ramo `versao-anterior-2026-11`.

Feito por [Marcelo Gomes Parreira](https://jmarcelogomesparreira-ship-it.github.io/).
