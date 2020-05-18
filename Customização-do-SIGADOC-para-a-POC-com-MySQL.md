Neste WIKI, o objetivo é detalhar os passos das configurações que possam ser necessárias para dar carga na base de dados, criar modelos configurar tipo, enfim as mais diversas configurações que são usuais. 

Este documento foi alterado em **04/05/2020**.

Este WIKI foca apenas em detalhes mais incomuns ou diferentes para usar o sistema, focando em configurações que geram dúvidas ou são complexas de serem resolvidas.

Com isso, a tabela de temporalidade, classificação documental não será abordada aqui.

A parte de cadastro de usuários, lotação, orgão, função, cargo e pessoa já foi explicado com o uso do XML, lembro e reforço que uma vez que começa a utilizar o XML se mexer nos cadastros via sistema, o XML não funcionará corretamente.

Não esquecer também que no sistema na aba SIGA já existe um manual de uso que irá nortear muito do seu trabalho, principalmente nas atividades usuais do sistema.

### Criando uma massa de dados

Para evitar duplicar textos usarei sempre as referências dos WIKI já criados.

### Criando o Orgão

Para criar um novo Orgão basta seguir os passos deste  [link](https://github.com/projeto-siga/siga/wiki/ImportacaoXML#criando-o-seu-%C3%B3rg%C3%A3o-no-banco-de-dados).

Neste link basicamente será a inserção de um registro na tabela cp_orgao_usuario. Para acessar o banco de dados do docker basta digitar:

```
mysql -u root -h 127.0.0.1 -p corporativo
```

Digite a senha, que por padrão é siga e faça a inserção conforme link acima, atente-se sempre se está em caixa baixa, pois o banco pode estar com case sensitive ativo.

### Criando e mantendo pessoas, lotação, cargo e função

Para isto basta seguir este  [link](https://github.com/projeto-siga/siga/wiki/ImportacaoXML#utilizando-o-webservice-de-importa%C3%A7%C3%A3o), para criar o arquivo XML e executar o comando para sincronizar a base.

Lembre-se que é possível executar quantas vezes quiser pois os dados são analisados e alterados conforme as suas atualizações.

## Permissão para o Orgão Criado
Após a inclusão do registro diretamente no banco de dados é possível, que em virtude do cache, os dados ainda não reflitam na aplicação, com isso entre na console do JBOSS através da url: http://[endereço IP ou nome no DNS]:9990/console/index.html, siga os passo:

Caso solicite a senha na console, o usuário é **admin** e a senha é **Admin.123**

- Em DEPLOYMENTS,
- Clique em siga.war
- No lado direito do dashboard irá aparecer uma série de informações à respeito dele
- Clique em Disable, neste texto: "The deployment  **siga.war**  is enabled and active.  Disable"
- Espere concluir a tarefa, e na mesma dashboard o texto ficará: The deployment  **siga.war**  is enabled and active.  Enable
- Clique em enable e aguarda a mensagem de sucesso.

Agora irá aparecer o orgão nas listas de permissões. Não esquecer de fazer um refresh na tela (F5 ou CTRL+F5).
Após incluir o orgão acima, é necessário que você configure as permissões dele. Para isso é necessário que entre em:

- SIGA > Gestão de Identidade > Configurar Permissões
- Escolha a Abrangência: orgão usuário
- Escolha o orgão criado
- Abaixo estão todas as permissões, basta proibir ou permitir
- Lembrando que uma vez marcado já estará valendo não sendo necessário salvar.

(*) Lembre-se que é possível criar outras permissões por perfil, usuário ou lotação conforme a necessidade do seu modelo de negócio.
(**) O usuário ZZ99999 é um **superadmin** vamos dizer assim, ele tem permissão para fazer praticamente tudo, recomendo fortemente criar as permissões similares para um usuário do orgão.

Ao pensar em permissões é uma boa prática, montar e discutir com as pessoas as permissões, grupos de usuário antes de começar a criar as permissões no sistema.
## Padrão do Acesso aos documentos

Por padrão o acesso aos documentos são públicos, porém caso o órgão queira é possível mudar para Limitado ao Órgão, para isso no arquivo standalone.xml a variável de ambiente:
```
<property name="siga.doc.acesso.limitado" value="false"/>
```
Substituir o false por true.

## Limpando o Marcador

O Marcador tem itens como Retenção de INSS e Idoso, é possível removê-los para isso deve entrar no banco de dados.

```
mysql -u root -h 127.0.0.1 -p corporativo
```

Digite a senha, que por padrão é siga e faça a inserção conforme link acima, atente-se sempre se está em caixa baixa, pois o banco pode estar com case sensitive ativo.

Para remover o Retenção de INSS do marcador
```
delete from corporativo.cp_marcador where id_marcador = 1002;
```

Para remover o Idoso do marcador
```
delete from corporativo.cp_marcador where id_marcador = 1001;
```

## Documentos não eletrônicos
Por padrão o sistema somente utiliza documento eletrônico, isto nada mais é que uma configuração, então caso queira siga os passos:

- Caso não esteja na Mesa Virtual, clique em: SIGA > Módulos > Documentos
- Vá em Ferramentas > Cadastro de Configurações
- Clique em Incluir Configuração
- Em Tipo de Configuração, selecione: Eletrônico
- Em situação, escolha: Pode
- Em órgão, selecione o orgão que deseja
- E finalmente clique em ok.
## Movimentar/Tramitar documentos
Para permitir que o órgão possa tramitar documentos, siga os passos:

- Caso não esteja na Mesa Virtual, clique em: SIGA > Módulos > Documentos
- Vá em Ferramentas > Cadastro de Configurações
- Clique em Incluir Configuração
- Em Tipo de Configuração, selecione: Movimentar
- Em situação, escolha: Pode
- Em órgão, selecione o orgão que deseja
- E finalmente clique em ok.
## Movimentar/Tramitar documentos assinados com senha
Para permitir que o órgão possa tramitar documentos, siga os passos:

- Caso não esteja na Mesa Virtual, clique em: SIGA > Módulos > Documentos
- Vá em Ferramentas > Cadastro de Configurações
- Clique em Incluir Configuração
- Em Tipo de Configuração, selecione: Movimentar
- Em situação, escolha: Pode
- Em Tipo de Movimentação, selecione: Assinatura com senha
- Em órgão, selecione o orgão que deseja
- E finalmente clique em ok
- Clique em Incluir Configuração, novamente
- Em Tipo de Configuração, selecione: Movimentar
- Em situação, escolha: Pode
- Em Tipo de Movimentação, selecione: Assinatura de Movimentação com senha
- Em órgão, selecione o orgão que deseja
- E finalmente clique em ok.
### Remover publicação no Boletim
- Caso não esteja na Mesa Virtual, clique em: SIGA > Módulos > Documentos
- Vá em Ferramentas > Cadastro de Configurações
- Clique em Incluir Configuração
- Em Tipo de Configuração, selecione: Movimentar
- Em situação, escolha: Proibido
- Em Tipo de Movimentação, selecione: Agendamento de Publicação no DJE
- Em órgão, selecione o orgão que deseja
- E finalmente clique em ok
- Clique em Incluir Configuração, novamente
- Em Tipo de Configuração, selecione: Movimentar
- Em situação, escolha: Proibido
- Em Tipo de Movimentação, selecione: Solicitação de Publicação no Boletim
- Em órgão, selecione o orgão que deseja
- E finalmente clique em ok.
- Clique em Incluir Configuração, novamente
- Em Tipo de Configuração, selecione: Movimentar
- Em situação, escolha: Proibido
- Em Tipo de Movimentação, selecione: Pedido de Publicação no DJE
- Em órgão, selecione o orgão que deseja
- E finalmente clique em ok.
- Clique em Incluir Configuração, novamente
- Em Tipo de Configuração, selecione: Movimentar
- Em situação, escolha: Proibido
- Em Tipo de Movimentação, selecione: Notificação de Publicação no Boletim
- Em órgão, selecione o orgão que deseja
- E finalmente clique em ok.
- Clique em Incluir Configuração, novamente
- Em Tipo de Configuração, selecione: Movimentar
- Em situação, escolha: Proibido
- Em Tipo de Movimentação, selecione: Publicação no Boletim
- Em órgão, selecione o orgão que deseja
- E finalmente clique em ok.
(*) Está configuração é grande mas é bem simples e repetitiva como podem notar, e irá retirar o botão de publicação no boletim.
### Habilitando a Origem Interno Importado na Espécie Documental
Quando se altera uma espécie documental incluindo a origem "Interno Importado", é preciso que em cadastro de modelo seja criado uma documento Folha de Rosto Documento Interno, caso não faça, irá gerar um erro.
Para criar o modelo siga os passos:

- Caso não esteja na Mesa Virtual, clique em: SIGA > Módulos > Documentos
- Vá em Ferramentas > Cadastro de Espécies
- Selecione a Espécie que irá alterar, ou clique em incluir
- Em origem, marque Interno Importado
- Clique em ok
Com isto, está habilitado o Interno Importado na espécie documental.
Agora é preciso cadastrar o modelo para ele, como segue:

Caso não esteja na Mesa Virtual, clique em: SIGA > Módulos > Documentos
- Vá em Ferramentas > Cadastro de Modelos
- Clique em Novo Modelo
- Digite no campo nome: Folha de Rosto - Expediente Interno
- Digite uma descrição
- Em espécie, selecione a mesma que foi alterada acima
- Em tipo de modelo, selecione: Freemarker
- No campo ao lado, cole este texto:
```
[@entrevista]
[/@entrevista]

[@documento]
    [@primeiroCabecalho]
        [@cabecalhoCentralizadoPrimeiraPagina/]
    [/@primeiroCabecalho]

    [@cabecalho]
        [@cabecalhoCentralizado/]
    [/@cabecalho]

        <table width="100%" border="0" cellpadding="12" cellspacing="12" bgcolor="#FFFFFF">
	    <tr>
              <td width="50%" align="left" style="font-family:Arial;font-size:10pt;font-weight: bold;"><b>Expediente Interno N&ordm; ${doc.codigo}</b></td>
              <td width="50%" align="right" style="font-family:Arial;font-size:10pt;font-weight: bold;"><b>${doc.dtExtenso!}</b></td>
	    </tr>
	</table>

        <br/>
        <div style="font-family:Arial;font-size:10pt;">
	    <table width="100%" border="0" cellpadding="12" cellspacing="12" bgcolor="#FFFFFF">
	        <tr>
		    <td width="25%">Número Original:</td>
		    <td width="75%">${doc.numExtDoc!}</td>
		</tr>
		<tr>
                    <td>Número no Sistema Antigo:</td>
		    <td>${doc.numAntigoDoc!}</td>
		</tr>
		<tr>
		    <td>Forma:</td>
		    <td>${doc.exFormaDocumento.descrFormaDoc!}</td>
		</tr>
		<tr>
		    <td>Modelo:</td>
		    <td>${doc.exModelo.nmMod!}</td>
		</tr>
		<tr>
		    <td>Subscritor:</td>
	  	    <td>${doc.subscritorString!}</td>
		</tr>
		<tr>
		    <td>Destinatário:</td>
		    <td>${doc.destinatarioString!}</td>
		</tr>
		<tr>
		    <td>Descrição:</td>
		    <td>${doc.descrDocumento!}</td>
		</tr>
		<tr>
		    <td>Cadastrante:</td>
		    <td>${doc.cadastrante.descricao!}</td>
		</tr>
		<tr>
		    <td>Data do cadastro:</td>
		    <td>${doc.dtRegDocDDMMYYHHMMSS!}</td>
		</tr>
            </table>
        </div>   

    [@primeiroRodape]
        [@rodapeClassificacaoDocumental/]
    [/@primeiroRodape]

    [@rodape]
        [@rodapeNumeracaoADireita/]
    [/@rodape]    

[/@documento]
```
- Clique em ok, para salvar o modelo.

(*) Lembrando que este é um modelo, você pode customizar e alterar conforme a necessidade do órgão.

### Outros Documentos
A descrição da criação de um modelo é válido para as outras espécies documentais e modelos que forem criados conforme a necessidade de cada órgão, lembre-se sempre que existe uma linha tênue entre a quantidade de espécies documentais e modelos e o olho do usuário, se você exagerar ele sempre escolherá o mais fácil para ele, se tiver muito pouco o usuário irá reclamar que tem muito campo sem utilidade.

### Permitindo incluir a descrição nos Documentos/Processos

Para isto basta em Mesa Virtual ou no módulo Documentos:
- Clicar em Ferramentas > Editar Configurações
- Clicar em Incluir Configurações
- Em tipo de configuração escolher: Editar descrição
- Em situação: pode
- Em órgão: escolha o orgão que deseja ou deixar em branco para todos
- Clicar em ok