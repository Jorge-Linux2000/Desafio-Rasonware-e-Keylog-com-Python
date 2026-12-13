# Desafio-Rasonware-e-Keylog-com-Python
Trabalho a ser entregue ao projeto de Rasonware e Keylog com Python do curso de CyberSegurança da DIO

*O presente trabalho será apresentado através de uma documentação crítica de acordo com os conhecimentos adquiridos no treinamento*

- 1 - _O Rasonware_
    - O ataque do tipo rasonware, de acordo com o artigo publicado por Matthew Kosinski no site da IBM (https://www.ibm.com/br-pt/think/topics/ransomware),é um ataque cibernético no qual utiliza-se de uma ferramenta para invasão do sistema alvo e com um código e uma chave de criptografia, todos os arquivos encontrados no servidor é criptografado e se torna inacessível. Esse ataque é comunicado à vítima e solicitado um resgate, geralmente pago em bitcoins, para que seja fornecido a chave de descriptografia e que se possa retornar o acesso aos dados e sistemas.
    - O rasonware é hoje uma das principais ameaças cibernéticas do planeta. Ainda de acordo com artigo, estima-se que, em 2026, o custo médio global de uma violação de dados atingiu US$ 4,99 milhões e os ataques orientados por ferramentas de IA aumentaram em 56%.
    - Conforme o site CrowdStrike no artigo publicado em fevereiro de 2025, por Kurt Baker (https://www.crowdstrike.com/en-us/cybersecurity-101/ransomware/types-of-ransomware/), os mais comuns tipos de rasonware são:
      * Crypto ransonware -> Um dos mais danosos e mais bem conhecidas técnicas de rasonware;
      * Lockers -> Bloqueia completamente todo o sistema, torna-se seus arquivos e aplicações inacessíveis. Geralmente apresenta um contador na tela para aumentar a urgência do pagamento do resgate;
      * Scareware -> trata-se de uma técnica onde um falso vírus aparentemente foi detectado em seu computador e se você pagar imediatamente o problema será solucionado. Alguns tipos de código malicioso com essa técnica apresenta pop-up's na tela e outros são capazes de bloquear o computador;
      * Doxware ou Leakware -> tem o intuito de distribuir informações sensíveis da pessoa ou companhia na internet, logo, pela causa do pânico nos envolvidos, os mesmos pagam para que seus dados não sejam vazados na internet;
      * RaaS (Ransonware as a Service) -> essa técnica refere-se a hospedagem anônima por um "hacker profissional", ou seja, uma técnica mais elaborada, onde o mesmo manipula vários aspectos do ataque distribuindo o rasonware para coletar pagamentos e reestabelecer o acesso. Exemplos: _BadRabbit_, _BitPaymer_, _Cerber_, _Cryptolocker_, _Locky_, _NetWalker_, etc.
    - O artigo apresenta algumas dicas importantes para evitar ataques do tipo rasonware, dente elas destacam-se:
      * Boas práticas de TI e uso de computadores e dispositivos informáticos;
      * Implementar e efetivamente continuar a melhoria de segurança e boas práticas no uso de e-mail;
      * Endpoints com antivírus atualizado;
      * Manter um backup offline (sem acesso à internet);
      * Acesso restrito à infraestrutura;
      * Implementação de programa de IAM (Identify and Access Management);
      * Desenvolver um plano de respostas à incidentes.
  
- 2 - _Rasonware usando Python_
    - A utilização do python como ferramenta para a criação de rasonware vai de encontro ao objetivo do curso que é de treinamento e conhecimento do funcionamento. Todavia, destaca-se que as ferramentas mais utilizadas nesse tipo de técnica são C e C++.
    - De acordo com o artigo publicado no site DEV Community (https://dev.to/alexcybersmith/which-programming-languages-fuel-todays-malware-attacks-3lja) a escolha da linguagem a ser utilizada para o cyberataque é secudária. Haja vista que depende muito do objetivo a ser alcançado e das tecnologias e ferramentas que a linguagem escolhida utiliza. Entretanto, de acordo com estudos e obsrvações, os códigos maliciosos mais sofisticados são escritos em C e C++. Essas linguagens de programação são capazes de acessar baixo nível de recurso nos sistemas operacionais e dificultar as análises e detecção.
    - Ainda conforme o artigo da DEV Community, os cyberataques utilizam bastante o PowerShell no Windows e Bash nos sistemas Unix-like. Ou seja, os prompts de linha de comandos, combinados com códigos e bibliotecas das linguagens C e C++ são os principais softwares utilizados para cyberataques.
 

  Referências bibliográficas:

  _DEV Community_ https://dev.to/alexcybersmith/which-programming-languages-fuel-todays-malware-attacks-3lja
  _IBM_ https://www.ibm.com/br-pt/think/topics/ransomware
  _CrowdStrike_ https://www.crowdstrike.com/en-us/cybersecurity-101/ransomware/types-of-ransomware/
