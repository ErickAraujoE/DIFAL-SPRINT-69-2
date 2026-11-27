Instruções de publicação e compilação:

1 - Compilação Angular:
    - No projeto Br.Gov.Sp.Fazenda.DIFAL, na pasta Angular, executar os seguintes comandos de acordo com o ambiente destino:
     (Necessário um tipo de compilação para cada ambiente, por causa do nome do Diretório no servidor DEV = DIFALDEV, QA = DIFALQA, Hml = DIFAL):

        Desenvolvimento Local: ng build --deployUrl=/DIFAL/Bundles/AngularOutput/ --watch

        Desenvolvimento Dev: npm run Devbuild

        Desenvolvimento QA: npm run DevQAbuild

        Homologação: npm run DIFALbuild       

2 - Realizar o Publish da aplicação normalmente, e Adicionar a pasta "Bundles" gerada na compilação do Angular.
    Sempre deletar a pasta "Bundles" do Servidor ao antes de realizar o deploy


    Usuários Conta de Serviços utilizados no acesso ao Banco de Dados SQL Server:

    Desenvolvimento/QA: intra\CSG_difal_d$
    Homologação: intra\CSG_difal_h$
    Produção: intra\CSG_difal_p$
