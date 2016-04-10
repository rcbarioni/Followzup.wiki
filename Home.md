# Home

Esse é o wiki do projeto Followzup e sua documentação está assim distribuída:

1. No próprio website do serviço ([Followzup.com](http://www.followzup.com)) - Dirigida aos gestores de canais de informações e usuários de dispositivos móveis. Nessa documentação, não são aprofundados os detalhes do projeto, mas tão somente os exemplos de uso das APIs e as adaptações necessárias nos sistemas para viabilizar a comunicação com o webservice.

2. Neste wiki - Dirigida aos participantes de seu desenvolvimento, gestores interessados na viabilização de novas implementações do serviço ou simplesmente interessados em conhecer as soluções técnicas adotadas.


# Índice deste wiki

1. Home - Introdução ao projeto
2. Definição da base de dados
... (vamos complementando aos poucos)


# O projeto

O Followzup implementa um serviço de comunicação assíncrona entre aplicações e dispositivos móveis. Com o Followzup, os administradores de sistemas podem enviar mensagens a seus usuários, sem que seja necessário desenvolver e publicar aplicativos específicos para esse fim.

A troca de informações entre aplicações e dispositivos móveis é criptografada por meio dos protocolos AES e RSA (chaves assimétricas), promovendo sigilo em todo trajeto percorrido pela informação. 

Cada aplicação e cada dispositivo móvel possui seu próprio par de chaves assimétricas (RSA). As chaves públicas correspondentes a cada par de chaves RSA são distribuídas para as respectivas aplicações através do download de uma API, e as chaves públicas correspondentes a cada par de chaves RSA são enviadas aos respectivos dispositivos móveis no momento em que esses dispositivos são registrados no sistema.

A comunicação entre aplicações e dispositivos móveis são intermediadas pelo webservice Followzup, o qual mantém em sua base de dados, todas as chaves privadas dos pares respectivos (RSA), de cada aplicação e de cada dispositivo. O webservice Followzup é uma grande base de chaves privadas.

 