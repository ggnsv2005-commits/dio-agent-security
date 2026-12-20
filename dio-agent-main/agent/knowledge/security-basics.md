# Fundamentos de segurança

## Conceitos básicos

- Vulnerabilidade: uma fraqueza em um sistema, código ou configuração que pode ser explorada.
- Ameaça: algo ou alguém que pode explorar essa fraqueza e causar dano.
- Risco: a chance de uma ameaça explorar uma vulnerabilidade, combinada com o dano que isso causaria.

## A tríade CIA

- Confidencialidade: só quem tem permissão acessa a informação.
- Integridade: a informação não é alterada de forma indevida.
- Disponibilidade: o sistema e os dados estão acessíveis quando necessário.

## Como avaliar uma falha

- Impacto: o que se perde se a falha for explorada.
- Probabilidade: o quão fácil e provável é a exploração.
- Severidade: a combinação de impacto e probabilidade, em níveis como baixa, média, alta e crítica.

## Boas práticas

- Princípio do menor privilégio: cada pessoa e cada serviço recebe só o acesso de que precisa.
- Validação de entrada: nunca confie no que a pessoa digitou.
- Consultas parametrizadas: nunca monte SQL juntando texto digitado.
- Atualizações em dia: aplique correções de segurança com frequência.
- Segredos fora do código: senhas e chaves não ficam escritas no repositório.
- Registro e monitoramento: guarde logs para perceber e investigar problemas.