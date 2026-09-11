### Attachment IX from Ordinance 671/2021

REQUISITOS DO REGISTRADOR ELETRÔNICO DE PONTOVIA PROGRAMA - REP-P

O REP-P deve apresentar os seguintes requisitos:

<ol>
   <li>
      Permitir a identificação da organização e do trabalhador.
   </li>
   <li>
      Possuir ou acessar relógio que mantenha sincronismo com a Hora Legal Brasileira (HLB) disseminada pelo Observatório Nacional (ON), com uma variação de no máximo 30 (trinta) segundos.
   </li>
   <li>
      Todo coletor de marcação de registro de ponto conectado ao REP-P deve exibir relógio não-analógico contendo horas, minutos e segundos no momento da marcação.
   </li>
   <li>
      As marcações registradas realizadas no REP-P devem ser oriundas de coletor on-line (conectado ao REP-P), podendo excepcionalmente estar off-line (não conectado ao REP-P).
   </li>
   <li>
      No caso de registro off-line, as marcações devem ser enviadas posteriormente no primeiro momento em que o coletor entrar em modo on-line (conectado ao REP-P), garantidas as normas de segurança da informação contidas nesta Portaria.
   </li>
   <li>
      Acesso a meio de armazenamento com redundância, alta disponibilidade e confiabilidade, denominado Armazenamento de Registro de Ponto - ARP.
      <br>
      As seguintes operações devem ser gravadas na ARP:
      <br>
      <ol>
         <li>
            inclusão ou alteração das informações do empregador, armazenando os dados de data, hora e responsável pela inclusão ou alteração; tipo de identificador do empregador (CNPJ ou CPF); identificação do empregador; CEI/CAEPF/CNO, caso exista; razão social ou nome; e local da prestação do serviço ou endereço do estabelecimento ao qual o empregado esteja vinculado, quando exercer atividade externa ou em instalações de terceiros;
         </li>
         <li>
            ajuste do relógio, armazenando os dados de data antes do ajuste, hora antes do ajuste, data ajustada e hora ajustada, além de identificação do responsável pelo ajuste do relógio;
         </li>
         <li>
            inserção, alteração e exclusão de dados de empregado, armazenando os dados de data e hora da operação, tipo de operação, número do CPF, nome do empregado e demais dados necessários à identificação do trabalhador pelo REP, além de identificação do responsável pela operação;
         </li>
         <li>
            eventos sensíveis do REP, considerando seus respectivos códigos; e
         </li>
         <li>
            marcação de ponto, armazenando número do CPF, data e hora da marcação, fuso horário da marcação, data e hora da gravação do registro, fuso horário da gravação do registro, identificador do coletor e código hash (SHA-256).
         </li>
      </ol>
   </li>

   <br>
   <p style="background-color: yellow; color: black">
      OBS: Cada estabelecimento terá sua própria sequência de NSR, consistindo em numeração sequencial em incrementos unitários, iniciando-se em 1 na primeira operação do REP em relação ao estabelecimento.
   </p>
   <br>

   <li>
      Os dados armazenados na ARP não devem ser apagados ou alterados, direta ou indiretamente, pelo prazo mínimo legal.
   </li>
   <li>Realizar marcação de ponto, composta dos seguintes passos:
      <ol>
         <li>
            receber de forma inequívoca a identificação do trabalhador, valendo-se de serviços informáticos que garantam a disponibilidade permanente desta funcionalidade;
         </li>
         <li>
            obter a data e a hora de registro do ponto de forma confiável;
         </li>
         <li>
            registrar a marcação de ponto na ARP; e
         </li>
         <li>
            disponibilizar Comprovante de Registro de Ponto do Trabalhador conforme arts. 8º e 9º.
         </li>
      </ol>
   </li>
   <li>
      Caso seja adotado o formato impresso para o Comprovante de Registro de Ponto do Trabalhador, a impressão deverá ser feita em cor contrastante com o papel, em caracteres legíveis com a densidade horizontal máxima de oito caracteres por centímetro e o caractere não poderá ter altura inferior a três milímetros.
   </li>
   <li>
      O registro da marcação de ponto gravada na ARP consistirá dos seguintes campos:
      <ol>
         <li>
            NSR;
         </li>
         <li>
            CPF do Trabalhador;
         </li>
         <li>
            data da marcação;
         </li>
         <li>
            horário de marcação, composto de hora, minutos e fuso horário;
         </li>
         <li>
            data da gravação do registro;
         </li>
         <li>
            horário da gravação do registro, composto de hora, minutos e fuso horário;
         </li>
         <li>
            identificação do coletor; e
         </li>
         <li>
            código hash (SHA-256).
         </li>
      </ol>
   </li>
   <li>
      Gerar o Arquivo Fonte de Dados - AFD, a partir dos dados armazenados na ARP, em conformidade com o Anexo I desta Portaria.
   </li>
   <li>
      Possibilitar a geração do AFD para um determinado intervalo temporal.
   </li>
   <li>
      Todos os equipamentos e programas informatizados que integram o REP-P devem apresentar alta disponibilidade, de modo a não comprometer o serviço de registro de ponto em qualquer uma de suas etapas.
   </li>
</ol>