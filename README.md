# Testes com Hydra e comparação com Medusa

> \[!IMPORTANT\] **Aviso de finalidade educacional e ambiente
> controlado**
>
> Todos os testes e imagens apresentados neste repositório possuem
> finalidade exclusivamente educacional e fazem parte das atividades
> práticas solicitadas pela plataforma **DIO (Digital Innovation One)**,
> por meio do curso de **CyberSegurança**.
>
> Todos os experimentos foram realizados em ambiente local e controlado,
> utilizando máquinas virtuais configuradas em rede **Host-Only**. Os
> endereços IP exibidos nas capturas de tela pertencem às máquinas
> virtuais utilizadas no laboratório e não correspondem a endereços de
> sistemas de terceiros.
>
> As capturas de tela podem conter comandos, parâmetros e resultados das
> ferramentas utilizadas durante as atividades práticas. Essas
> informações são disponibilizadas exclusivamente como evidências
> documentais do aprendizado.
>
> Este repositório contém apenas documentação, explicações técnicas e
> imagens. Não são disponibilizados scripts ou arquivos executáveis
> desenvolvidos durante os estudos.
>
> O objetivo é compreender o funcionamento de ferramentas de segurança
> cibernética, identificar possíveis vulnerabilidades e estudar
> mecanismos de prevenção e proteção.
>
> **Todos os procedimentos foram realizados em ambiente próprio e
> autorizado. Não utilize as técnicas apresentadas contra sistemas sem
> autorização expressa de seus responsáveis.**

## Testes com Hydra

Seguindo os testes com o Hydra, foi identificado um repositório no
GitHub com documentação de fácil compreensão e diversas possibilidades
de estudo na área de segurança cibernética.

Tanto os testes de FTP quanto os de HTTP foram executados com sucesso.
Durante as atividades, foi possível observar como sistemas com
mecanismos de proteção defasados podem ser comprometidos, colocando em
risco os serviços e dados hospedados.

Esses resultados evidenciam a importância de boas práticas de segurança,
como a conscientização dos usuários sobre engenharia social, a
utilização de senhas fortes e complexas e a implementação de mecanismos
de limitação de tentativas de autenticação.

## Resultados encontrados

Durante os testes realizados com o Hydra, foi possível identificar, no
ambiente de laboratório do Metasploit, outra combinação de usuário e
senha além das credenciais padrão `msfadmin:msfadmin`.

Também foi identificada a combinação `user:user`. Isso ocorreu porque,
no teste com o Hydra, foi utilizada uma lista de usuários e senhas maior
do que a empregada no Medusa, ampliando as possibilidades de
identificação de credenciais válidas.

Um dos aspectos que facilitou a utilização do Hydra foi sua maneira de
apresentar os resultados, destacando as combinações de credenciais que
obtiveram sucesso. Dessa forma, a saída padrão apresenta os resultados
relevantes, enquanto a visualização de todas as tentativas pode ser
habilitada por meio do modo verboso.

## Comparação entre Medusa e Hydra

Durante os testes realizados, foi possível observar diferenças na
apresentação dos resultados entre as ferramentas Medusa e Hydra.

O Hydra apresenta uma saída mais objetiva e organizada por padrão,
facilitando a identificação das credenciais encontradas. Outro detalhe
interessante é o destaque visual aplicado à combinação de usuário e
senha identificada como válida, utilizando negrito no terminal.

Além disso, o Hydra possui uma interface gráfica chamada **xHydra**, que
facilita a configuração dos testes e permite uma visualização mais
intuitiva dos parâmetros utilizados, contribuindo para o entendimento do
usuário sobre as operações que está realizando.

Já o Medusa apresenta uma quantidade maior de informações durante a
execução, o que pode tornar a leitura da saída um pouco mais trabalhosa,
principalmente quando são utilizadas listas maiores de usuários e
senhas.

Entretanto, ambas as ferramentas permitem controlar o nível de
detalhamento das informações exibidas. Portanto, essa diferença está
principalmente na forma como cada ferramenta apresenta seus resultados
por padrão, e não necessariamente em uma superioridade funcional de uma
sobre a outra.

## Conclusão

Os testes demonstraram que Hydra e Medusa são ferramentas úteis para
avaliar a segurança de mecanismos de autenticação em ambientes
autorizados. Embora apresentem diferenças na interface e na organização
dos resultados, ambas permitem realizar testes de segurança. A atividade
também reforçou a importância de políticas de senhas fortes, limitação
de tentativas de login e outros mecanismos de proteção contra ataques de
força bruta.
