# projeto-dio-brute-force-medusa
explicando o que eu aprendi pq tô sem acesso ao pc
vou explicar de forma rápida e resumida o que são os brute force, esse conteúdo é direcionado ao âmbito educacional.
vou explicar de forma rápida e resumida o que são os brute force.
Brute force é um ataque em que explora falhas do sistema e do usuário, como vulnerabilidades de sistemas antigos ou senhas fáceis e previsíveis.
o Laboratório serve pra testar essas fraquezas em um ambiente controlado e seguro, Kali Linux age como atacante e o Metasploitable2 como alvo desse ataque.
as Ferramentas são:
Nmap que serve para descobrir portas abertas 
Medusa que é um sistema sotificado de quebrar senhas, e também utilizando pra quebrar senhas previsíveis
e por último Wordlist que são as listas de usuários e senhas mais comum da internet, que o Medusa usa pra acessar o site vulnerável
pra atacar o FTP a Medusa usa o comando " medusa -h [IP ALVO] -U users.txt -P passwords.txt -M ftp ".
no ataque pela Web a Medusa preenche as informações e vê se aparece mensagem de falha ou sucesso.
no ataque SMB, a Medusa faz a tentativa de login com a mesma e única senha previsível em vários usuários diferentes, pra evitar o bloqueio por tentativas erradas, comando " medusa -h [IP ALVO] -U users.txt -p "msfadmin" -M smbnt ".
para se proteger insistir em senhas fortes, cobrar a troca de senha padrão de empresa como Welcome123 para uma senha mais forte, ativar autenticação em dois fatores, pra dificultar o ataque, bloqueio por CAPTCHA e IP
trocar versões do sistema antigo para versões mais sotificadas e desativar sistemas antigos inúteis.
aprendi técnicas de proteção e ataque de dados nesse curso.
