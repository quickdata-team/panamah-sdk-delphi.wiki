```delphi
...
var
    X, I: Integer;
    PendingResourcesList: IPanamahPendingResourcesList;
    PendingResources: IPanamahPendingResources;
    Produto: IPanamahProduto;
begin
    ...
    with TPanamahStream.GetInstance do
    begin
        //Inicializando API de Streaming
        Init(
            GetEnvironmentVariable('PANAMAH_AUTHORIZATION_TOKEN'),
            GetEnvironmentVariable('PANAMAH_SECRET'),
            'Id do assinante'
        );
        PendingResourcesList := GetPendingResources;
        for I := 0 to PendingResourcesList.Count - 1 do
        begin
            PendingResources := Result.PendingResources[I];
            for X := 0 to PendingResources.Models.Count - 1 do
            begin
                if PendingResources.Models[X].ModelName = 'PRODUTO' then
                begin
                    Produto := PendingResources.Models[X] as IPanamahProduto;
                    //Pegar produto na base
                    ProdutoDB := GetProductFromDatabase(PendingResources[X].Id);
                    Produto.Id := ProdutoDB.Id;
                    Produto.Descricao := ProdutoDB.Descricao;
                    Produto.PesoVariavel := ProdutoDB.PesoVariavel;
                    Produto.SecaoId := ProdutoDB.SecaoId;
                    Produto.Ativo := ProdutoDB.Ativo;
                    Produto.Eans := TPanamahProdutoEanList.Create;
                    //Caso tenha só um EAN
                    Ean := TPanamahProdutoEan.Create;
                    Ean.Id := ProdutoDB.CodigoEAN;
                    Ean.Tributado := True;
                    Produto.Eans.Add(Ean);
                    Stream.Save(Produto);
                end;
            end;
        end;
    end;
    ...
end;
```