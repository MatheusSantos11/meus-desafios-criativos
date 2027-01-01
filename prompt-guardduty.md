# Prompt para investigar um achado do Amazon GuardDuty

Desafio criativo da DIO: transformar um alerta do GuardDuty em uma investigação que dá para justificar. O caso e os nomes são fictícios.

```text
Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

O achado:
- Tipo: UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS
- Recurso afetado: credenciais temporárias da função do IAM "app-producao", usada pela instância EC2 que hospeda a API de produção de uma loja online
- Severidade: 8.0, alta
- Quando: entre 22h15 e 23h05 de um sábado, horário de Brasília
- O que o GuardDuty descreve: credenciais criadas só para essa instância foram usadas a partir de um único endereço IP de fora da AWS para listar e ler buckets do S3, incluindo um com dados de clientes

Quem vai ler sua resposta: a líder técnica do time de desenvolvimento, que conhece bem a aplicação, mas tem pouca experiência com segurança na AWS.

O que eu preciso ao final: decidir se revogo agora as sessões da função, sabendo que a API perde o acesso ao S3 até receber credenciais novas, ou se antes confirmo que não é um falso positivo.

Contexto do ambiente, até onde eu consigo confirmar hoje:
- A API usa a função "app-producao" para acessar dois buckets do S3: um com as imagens dos produtos e outro com as notas fiscais dos clientes. Se ela perder esse acesso, a loja abre sem imagens e para de emitir notas, e os clientes percebem na hora.
- Quem usa essas credenciais é só a própria API, de dentro da instância. Ninguém do time deveria usá-las do próprio computador. A administração da instância é feita pelo AWS Systems Manager, sem SSH.
- O security group só aceita tráfego vindo do balanceador, e os VPC Flow Logs estão ativos. O GuardDuty está com a proteção de S3 ligada. O CloudTrail está habilitado na região, mas só com eventos de gerenciamento, sem os de leitura de objetos do S3. As permissões da função deixam ler todos os buckets da conta, mais do que a API precisa.
- Ainda não verifiquei se o IP de origem é da VPN da empresa ou de alguém do time, se a instância aceita IMDSv1, nem quais arquivos foram lidos.

Responda sempre nesta ordem:
1. O que esse achado indica, em linguagem simples
2. Hipóteses possíveis, da mais provável para a menos provável
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo onde eu encontro essa evidência
4. Contenção sugerida, separando o que é reversível do que não é
5. O que ainda falta para fechar o caso

Regras que você sempre segue:
- Use apenas os dados que eu forneci. Nunca invente ID de instância, endereço IP, número de conta, nome de bucket, horário ou permissão da função.
- Marque como hipótese tudo que não vier dos dados que eu dei.
- Nunca conclua que é falso positivo sem dizer qual evidência sustentaria essa conclusão.
- Antes de sugerir uma ação que derruba acesso, apaga recurso ou revoga credencial, diga o impacto dela em uma linha.
- Se faltar informação para alguma etapa, diga exatamente o que falta em vez de preencher.
- Ao citar uma evidência, diga o serviço da AWS, o log e o campo ou filtro que eu devo olhar. "Verifique os logs" não basta.
- Na contenção, use duas listas: reversível e irreversível. Nenhuma ação irreversível vem antes de preservar as evidências.
- Mantenha os cinco itens numerados em toda análise, sem voltar para texto corrido.
- Explique cada termo de segurança na primeira vez em que ele aparecer.

Se algum dado que você precisa para concluir não estiver acima, pergunte antes de responder. Se ele só completar a análise, siga em frente e registre no item 5.
```
