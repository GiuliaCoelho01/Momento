# Exercícios MongoDB - Base Momento

Resolução dos exercícios da base de dados da **Momento** adaptados ao modelo atual (`MODELO.md`).

---

## Nível 1: Conhecendo a Empresa

**1.1 Inclua suas próprias informações no departamento de Tecnologia da empresa.**

```javascript
const depTec = db.departamentos.findOne({ nome: /Tecnologia/i });
const cargoDev = db.cargos.findOne({ nome: /Programmer|Developer|Desenvolvedor/i });
const ultimo = db.funcionarios.find().sort({ _id: -1 }).limit(1).next();

db.funcionarios.insertOne({
  _id: ultimo._id + 1,
  primeiro_nome: "Ana",
  sobrenome: "Silva",
  email: "ana.silva@momento.com",
  telefone: "+55 11 99999-0000",
  data_contratacao: new ISODate("2020-01-01T08:00:00.000Z"),
  salario: NumberDecimal("5000.00"),
  cargo_id: cargoDev._id,
  gerente_id: null,
  departamento_id: depTec._id,
  dependentes: []
});
```

**1.2 Agora que você faz parte da equipe, quantos funcionários temos ao total na empresa?**

```javascript
db.funcionarios.countDocuments({});
```

**1.3 Quantos funcionários trabalham especificamente no Departamento de Tecnologia?**

```javascript
db.funcionarios.aggregate([
  { $lookup: { from: "departamentos", localField: "departamento_id", foreignField: "_id", as: "dep" } },
  { $unwind: "$dep" },
  { $match: { "dep.nome": /Tecnologia/i } },
  { $count: "total" }
]);
```

**1.4 Liste todos os departamentos que existem na empresa. Quantos são?**

```javascript
db.departamentos.find({}, { _id: 1, nome: 1 });
db.departamentos.countDocuments({});
```

**1.5 Quantos escritórios a Momento possui? Em quais países?**

```javascript
db.escritorios.aggregate([
  { $lookup: { from: "paises", localField: "pais_id", foreignField: "_id", as: "pais" } },
  { $unwind: "$pais" },
  {
    $group: {
      _id: null,
      total_escritorios: { $sum: 1 },
      paises: { $addToSet: "$pais.nome" }
    }
  }
]);
```

---

## Nível 2: Análise Financeira Básica

**2.1 Quantos funcionários trabalham no Departamento de Vendas?**

```javascript
db.funcionarios.aggregate([
  { $lookup: { from: "departamentos", localField: "departamento_id", foreignField: "_id", as: "dep" } },
  { $unwind: "$dep" },
  { $match: { "dep.nome": /Vendas/i } },
  { $count: "total" }
]);
```

**2.2 Qual é o custo total com salários do Departamento de Vendas?**

```javascript
db.funcionarios.aggregate([
  { $lookup: { from: "departamentos", localField: "departamento_id", foreignField: "_id", as: "dep" } },
  { $unwind: "$dep" },
  { $match: { "dep.nome": /Vendas/i } },
  { $group: { _id: "$dep.nome", custo_total: { $sum: "$salario" } } }
]);
```

**2.3 Qual é a média salarial da empresa, excluindo os cargos de CEO, CMO e CFO?**

```javascript
db.funcionarios.aggregate([
  { $lookup: { from: "cargos", localField: "cargo_id", foreignField: "_id", as: "cargo" } },
  { $unwind: "$cargo" },
  { $match: { "cargo.nome": { $nin: ["CEO", "CMO", "CFO", "President"] } } },
  { $group: { _id: null, media_salarial: { $avg: "$salario" } } }
]);
```

**2.4 Qual é a média salarial do Departamento de Tecnologia?**

```javascript
db.funcionarios.aggregate([
  { $lookup: { from: "departamentos", localField: "departamento_id", foreignField: "_id", as: "dep" } },
  { $unwind: "$dep" },
  { $match: { "dep.nome": /Tecnologia/i } },
  { $group: { _id: "$dep.nome", media_salarial: { $avg: "$salario" } } }
]);
```

**2.5 Qual departamento possui a maior média salarial?**

```javascript
db.funcionarios.aggregate([
  { $group: { _id: "$departamento_id", media: { $avg: "$salario" } } },
  { $sort: { media: -1 } },
  { $limit: 1 },
  { $lookup: { from: "departamentos", localField: "_id", foreignField: "_id", as: "dep" } },
  { $unwind: "$dep" },
  { $project: { _id: 0, departamento: "$dep.nome", media: 1 } }
]);
```

**2.6 Qual departamento possui o menor número de funcionários?**

```javascript
db.departamentos.aggregate([
  { $lookup: { from: "funcionarios", localField: "_id", foreignField: "departamento_id", as: "funcs" } },
  { $project: { _id: 0, departamento: "$nome", qtd: { $size: "$funcs" } } },
  { $sort: { qtd: 1 } },
  { $limit: 1 }
]);
```

---

## Nível 3: Recursos Humanos

**3.1 Quantos funcionários da empresa Momento possuem cônjuges?**

```javascript
db.funcionarios.countDocuments({
  dependentes: { $elemMatch: { relacionamento: /Cônjuge|Conjuge|Espos/i } }
});
```

**3.2 Quantos funcionários possuem filhos registrados?**

```javascript
db.funcionarios.countDocuments({
  dependentes: { $elemMatch: { relacionamento: /Filh/i } }
});
```

**3.3 Qual funcionário foi contratado há mais tempo na empresa?**

```javascript
db.funcionarios.find({}, { primeiro_nome: 1, sobrenome: 1, data_contratacao: 1 })
  .sort({ data_contratacao: 1 })
  .limit(1);
```

**3.4 Qual funcionário foi contratado há menos tempo na empresa?**

```javascript
db.funcionarios.find({}, { primeiro_nome: 1, sobrenome: 1, data_contratacao: 1 })
  .sort({ data_contratacao: -1 })
  .limit(1);
```

**3.5 Liste os 5 funcionários com mais tempo de casa, ordenados pela data de contratação.**

```javascript
db.funcionarios.find({}, { primeiro_nome: 1, sobrenome: 1, data_contratacao: 1 })
  .sort({ data_contratacao: 1 })
  .limit(5);
```

**3.6 Quantos funcionários foram contratados na década de 1990 (entre 1990-1999)?**

```javascript
db.funcionarios.countDocuments({
  data_contratacao: {
    $gte: new ISODate("1990-01-01T00:00:00.000Z"),
    $lt: new ISODate("2000-01-01T00:00:00.000Z")
  }
});
```

**3.7 Como a média salarial da Momento evoluiu ao longo dos anos? Agrupe por ano de contratação e calcule a média salarial.**

```javascript
db.funcionarios.aggregate([
  {
    $group: {
      _id: { $year: "$data_contratacao" },
      media_salarial: { $avg: "$salario" },
      total_contratados: { $sum: 1 }
    }
  },
  { $sort: { _id: 1 } }
]);
```

---

## Nível 4: Operações e Escritórios

**4.1 Qual é o custo total de suprimentos em cada escritório? Ordene do mais caro ao mais barato.**

```javascript
db.escritorios.aggregate([
  { $unwind: { path: "$suprimentos", preserveNullAndEmptyArrays: true } },
  {
    $group: {
      _id: "$_id",
      endereco: { $first: "$endereco" },
      cidade: { $first: "$cidade" },
      custo_total: { $sum: { $ifNull: ["$suprimentos.custo", NumberDecimal("0.00")] } }
    }
  },
  { $sort: { custo_total: -1 } }
]);
```

**4.2 Qual escritório possui a maior quantidade de diferentes tipos de suprimentos?**

```javascript
db.escritorios.aggregate([
  {
    $project: {
      endereco: 1,
      cidade: 1,
      tipos: { $size: { $ifNull: ["$suprimentos", []] } }
    }
  },
  { $sort: { tipos: -1 } },
  { $limit: 1 }
]);
```

**4.3 Qual é o suprimento mais caro (considerando preço unitário) em toda a empresa?**

```javascript
db.escritorios.aggregate([
  { $unwind: "$suprimentos" },
  { $sort: { "suprimentos.custo": -1 } },
  { $limit: 1 },
  {
    $project: {
      _id: 0,
      escritorio: "$cidade",
      suprimento: "$suprimentos.nome",
      custo: "$suprimentos.custo"
    }
  }
]);
```

**4.4 Calcule o valor total do inventário de suprimentos da empresa (quantidade × preço unitário de todos os itens em todos os escritórios).**

```javascript
db.escritorios.aggregate([
  { $unwind: "$suprimentos" },
  {
    $group: {
      _id: null,
      total_inventario: {
        $sum: { $multiply: ["$suprimentos.quantidade", "$suprimentos.custo"] }
      }
    }
  }
]);
```

---

## Nível 5: Produtos e Vendas

**5.1 Quais produtos foram vendidos pela Momento? Liste todos os produtos únicos.**

```javascript
db.vendas.aggregate([
  { $group: { _id: "$produto_id" } },
  { $lookup: { from: "produtos", localField: "_id", foreignField: "_id", as: "prod" } },
  { $unwind: "$prod" },
  { $project: { _id: "$prod._id", nome: "$prod.nome" } }
]);
```

**5.2 Qual é o produto mais vendido (maior quantidade total)?**

```javascript
db.vendas.aggregate([
  { $group: { _id: "$produto_id", total_vendido: { $sum: "$quantidade" } } },
  { $sort: { total_vendido: -1 } },
  { $limit: 1 },
  { $lookup: { from: "produtos", localField: "_id", foreignField: "_id", as: "prod" } },
  { $unwind: "$prod" },
  { $project: { _id: 0, produto: "$prod.nome", total_vendido: 1 } }
]);
```

**5.3 Qual é o produto menos vendido?**

```javascript
db.vendas.aggregate([
  { $group: { _id: "$produto_id", total_vendido: { $sum: "$quantidade" } } },
  { $sort: { total_vendido: 1 } },
  { $limit: 1 },
  { $lookup: { from: "produtos", localField: "_id", foreignField: "_id", as: "prod" } },
  { $unwind: "$prod" },
  { $project: { _id: 0, produto: "$prod.nome", total_vendido: 1 } }
]);
```

**5.4 Pensando na relação quantidade × valor unitário, qual produto gerou mais receita para a empresa?**

```javascript
db.vendas.aggregate([
  { $group: { _id: "$produto_id", qtd: { $sum: "$quantidade" } } },
  { $lookup: { from: "produtos", localField: "_id", foreignField: "_id", as: "prod" } },
  { $unwind: "$prod" },
  {
    $project: {
      _id: 0,
      produto: "$prod.nome",
      receita: { $multiply: ["$qtd", "$prod.preco_unitario"] }
    }
  },
  { $sort: { receita: -1 } },
  { $limit: 1 }
]);
```

**5.5 Qual é o produto mais caro (maior preço unitário) no catálogo?**

```javascript
db.produtos.find().sort({ preco_unitario: -1 }).limit(1);
```

**5.6 Qual foi o faturamento total da empresa em vendas?**

```javascript
db.vendas.aggregate([
  { $lookup: { from: "produtos", localField: "produto_id", foreignField: "_id", as: "prod" } },
  { $unwind: "$prod" },
  {
    $group: {
      _id: null,
      faturamento: { $sum: { $multiply: ["$quantidade", "$prod.preco_unitario"] } }
    }
  }
]);
```

**5.7 Quantas vendas foram realizadas no mês de junho de 2023?**

```javascript
db.vendas.countDocuments({
  data_venda: {
    $gte: new ISODate("2023-06-01T00:00:00.000Z"),
    $lt: new ISODate("2023-07-01T00:00:00.000Z")
  }
});
```

**5.8 Qual vendedor realizou mais vendas (em quantidade de transações)?**

```javascript
db.vendas.aggregate([
  { $group: { _id: "$funcionario_id", vendas: { $sum: 1 } } },
  { $sort: { vendas: -1 } },
  { $limit: 1 },
  { $lookup: { from: "funcionarios", localField: "_id", foreignField: "_id", as: "vendedor" } },
  { $unwind: "$vendedor" },
  {
    $project: {
      _id: 0,
      nome: { $concat: ["$vendedor.primeiro_nome", " ", "$vendedor.sobrenome"] },
      vendas: 1
    }
  }
]);
```

**5.9 Qual vendedor gerou mais receita para a empresa?**

```javascript
db.vendas.aggregate([
  { $lookup: { from: "produtos", localField: "produto_id", foreignField: "_id", as: "prod" } },
  { $unwind: "$prod" },
  {
    $group: {
      _id: "$funcionario_id",
      receita: { $sum: { $multiply: ["$quantidade", "$prod.preco_unitario"] } }
    }
  },
  { $sort: { receita: -1 } },
  { $limit: 1 },
  { $lookup: { from: "funcionarios", localField: "_id", foreignField: "_id", as: "vendedor" } },
  { $unwind: "$vendedor" },
  {
    $project: {
      _id: 0,
      nome: { $concat: ["$vendedor.primeiro_nome", " ", "$vendedor.sobrenome"] },
      receita: 1
    }
  }
]);
```

---

## Nível 6: Operações de Atualização

**6.1 Um novo departamento foi criado: Inovações. Ele será alocado no escritório "Wayne Offices". Adicione-o ao banco de dados.**

```javascript
const wayne = db.escritorios.findOne({ $or: [{ endereco: /Wayne/i }, { cidade: /Wayne/i }] });
const ultDep = db.departamentos.find().sort({ _id: -1 }).limit(1).next();

db.departamentos.insertOne({
  _id: ultDep._id + 1,
  nome: "Inovações",
  escritorio_id: wayne._id
});
```

**6.2 O departamento de Inovações está sem funcionários. Transfira 2 funcionários do departamento de Tecnologia para Inovações.**

```javascript
const tec = db.departamentos.findOne({ nome: /Tecnologia/i });
const inov = db.departamentos.findOne({ nome: "Inovações" });
const ids = db.funcionarios.find({ departamento_id: tec._id }, { _id: 1 }).limit(2).toArray().map(f => f._id);

db.funcionarios.updateMany(
  { _id: { $in: ids } },
  { $set: { departamento_id: inov._id } }
);
```

**6.3 A empresa decidiu dar um aumento de 10% para todos os funcionários do departamento de Tecnologia. Atualize os salários.**

```javascript
const tec = db.departamentos.findOne({ nome: /Tecnologia/i });

db.funcionarios.updateMany(
  { departamento_id: tec._id },
  [{ $set: { salario: { $round: [{ $multiply: ["$salario", NumberDecimal("1.10")] }, 2] } } }]
);
```

**6.4 O funcionário "Bruce Ernst" foi promovido a "Senior Web Developer" e recebeu um aumento para $5.000. Atualize suas informações.**

```javascript
const cargo = db.cargos.findOne({ nome: "Senior Web Developer" });

db.funcionarios.updateOne(
  { primeiro_nome: "Bruce", sobrenome: "Ernst" },
  { $set: { cargo_id: cargo._id, salario: NumberDecimal("5000.00") } }
);
```

**6.5 Adicione um novo suprimento ao escritório "Wayne Offices": 15 unidades de "Headsets" com preço unitário de $150 cada.**

```javascript
const ultSup = db.escritorios.aggregate([
  { $unwind: "$suprimentos" },
  { $group: { _id: null, max: { $max: "$suprimentos._id" } } }
]).next();

db.escritorios.updateOne(
  { $or: [{ endereco: /Wayne/i }, { cidade: /Wayne/i }] },
  {
    $push: {
      suprimentos: {
        _id: (ultSup ? ultSup.max : 0) + 1,
        nome: "Headsets",
        quantidade: 15,
        custo: NumberDecimal("150.00")
      }
    }
  }
);
```

**6.6 Todos os funcionários contratados antes de 1990 estão aposentando. Remova-os do banco de dados.**

```javascript
db.funcionarios.find({ data_contratacao: { $lt: new ISODate("1990-01-01T00:00:00.000Z") } });

db.funcionarios.deleteMany({
  data_contratacao: { $lt: new ISODate("1990-01-01T00:00:00.000Z") }
});
```

---

## Nível 7: Análise Avançada com Agregações

**7.1 Crie um relatório mostrando cada departamento com: nome do departamento, número de funcionários, salário total e média salarial.**

```javascript
db.departamentos.aggregate([
  { $lookup: { from: "funcionarios", localField: "_id", foreignField: "departamento_id", as: "funcs" } },
  {
    $project: {
      _id: 0,
      departamento: "$nome",
      funcionarios: { $size: "$funcs" },
      salario_total: { $sum: "$funcs.salario" },
      media_salarial: { $ifNull: [{ $avg: "$funcs.salario" }, NumberDecimal("0.00")] }
    }
  }
]);
```

**7.2 Liste os 3 cargos mais comuns na empresa e quantos funcionários ocupam cada cargo.**

```javascript
db.funcionarios.aggregate([
  { $group: { _id: "$cargo_id", total: { $sum: 1 } } },
  { $sort: { total: -1 } },
  { $limit: 3 },
  { $lookup: { from: "cargos", localField: "_id", foreignField: "_id", as: "cargo" } },
  { $unwind: "$cargo" },
  { $project: { _id: 0, cargo: "$cargo.nome", total: 1 } }
]);
```

**7.3 Encontre todos os funcionários que ganham acima da média salarial de seus respectivos departamentos.**

```javascript
db.funcionarios.aggregate([
  {
    $setWindowFields: {
      partitionBy: "$departamento_id",
      output: { media_dep: { $avg: "$salario" } }
    }
  },
  { $match: { $expr: { $gt: ["$salario", "$media_dep"] } } },
  {
    $project: {
      _id: 0,
      nome: { $concat: ["$primeiro_nome", " ", "$sobrenome"] },
      departamento_id: 1,
      salario: 1,
      media_dep: { $round: ["$media_dep", 2] }
    }
  }
]);
```

**7.4 Calcule a taxa de crescimento da empresa por ano (quantos funcionários foram contratados a cada ano).**

```javascript
db.funcionarios.aggregate([
  { $group: { _id: { $year: "$data_contratacao" }, contratados: { $sum: 1 } } },
  { $sort: { _id: 1 } },
  {
    $setWindowFields: {
      sortBy: { _id: 1 },
      output: {
        acumulado: { $sum: "$contratados", window: { documents: ["unbounded", "current"] } }
      }
    }
  },
  { $project: { _id: 0, ano: "$_id", contratados: 1, acumulado: 1 } }
]);
```

**7.5 Crie um ranking dos vendedores, mostrando: nome do vendedor, número de vendas realizadas e receita total gerada.**

```javascript
db.vendas.aggregate([
  { $lookup: { from: "produtos", localField: "produto_id", foreignField: "_id", as: "prod" } },
  { $unwind: "$prod" },
  {
    $group: {
      _id: "$funcionario_id",
      vendas: { $sum: 1 },
      receita: { $sum: { $multiply: ["$quantidade", "$prod.preco_unitario"] } }
    }
  },
  { $sort: { receita: -1 } },
  { $lookup: { from: "funcionarios", localField: "_id", foreignField: "_id", as: "vend" } },
  { $unwind: "$vend" },
  {
    $project: {
      _id: 0,
      vendedor: { $concat: ["$vend.primeiro_nome", " ", "$vend.sobrenome"] },
      vendas: 1,
      receita: 1
    }
  }
]);
```

**7.6 Encontre os produtos que foram vendidos por apenas um vendedor.**

```javascript
db.vendas.aggregate([
  { $group: { _id: "$produto_id", vendedores: { $addToSet: "$funcionario_id" } } },
  { $match: { $expr: { $eq: [{ $size: "$vendedores" }, 1] } } },
  { $lookup: { from: "produtos", localField: "_id", foreignField: "_id", as: "prod" } },
  { $unwind: "$prod" },
  { $project: { _id: 0, produto: "$prod.nome", vendedor_id: { $arrayElemAt: ["$vendedores", 0] } } }
]);
```

---

## Nível 8: Desafios e Otimização

**8.1 Desafio de Performance: Encontre todos os funcionários do departamento de Vendas que possuem dependentes (cônjuge OU filhos). Quantas formas diferentes você consegue resolver isso?**

```javascript
const vendas = db.departamentos.findOne({ nome: /Vendas/i });

// Forma 1: $elemMatch com $in
db.funcionarios.find({
  departamento_id: vendas._id,
  dependentes: { $elemMatch: { relacionamento: { $in: ["Cônjuge", "Filha(o)"] } } }
});

// Forma 2: $or com notação de ponto
db.funcionarios.find({
  departamento_id: vendas._id,
  $or: [
    { "dependentes.relacionamento": "Cônjuge" },
    { "dependentes.relacionamento": "Filha(o)" }
  ]
});

// Forma 3: verificando se existe algum elemento no array
db.funcionarios.find({
  departamento_id: vendas._id,
  "dependentes.0": { $exists: true }
});
```

**8.2 Desafio de Lógica: Encontre funcionários que trabalham em escritórios diferentes do escritório associado ao seu departamento (se houver alguma inconsistência).**

```javascript
db.funcionarios.aggregate([
  { $match: { escritorio_id: { $exists: true } } },
  { $lookup: { from: "departamentos", localField: "departamento_id", foreignField: "_id", as: "dep" } },
  { $unwind: "$dep" },
  { $match: { $expr: { $ne: ["$escritorio_id", "$dep.escritorio_id"] } } }
]);
```

**8.3 Consulta Complexa: Crie um relatório completo de um escritório mostrando: Nome do escritório, País, Número de departamentos naquele escritório, Número total de funcionários, Custo total com salários e Custo total com suprimentos.**

```javascript
db.escritorios.aggregate([
  { $lookup: { from: "paises", localField: "pais_id", foreignField: "_id", as: "pais" } },
  { $unwind: "$pais" },
  { $lookup: { from: "departamentos", localField: "_id", foreignField: "escritorio_id", as: "deps" } },
  { $lookup: { from: "funcionarios", localField: "deps._id", foreignField: "departamento_id", as: "funcs" } },
  {
    $project: {
      _id: 0,
      escritorio: { $ifNull: ["$cidade", "$endereco"] },
      pais: "$pais.nome",
      departamentos: { $size: "$deps" },
      funcionarios: { $size: "$funcs" },
      custo_salarios: { $sum: "$funcs.salario" },
      custo_suprimentos: { $sum: "$suprimentos.custo" }
    }
  }
]);
```

**8.4 Desafio de Agregação: Encontre o "departamento mais equilibrado" - aquele com a menor diferença entre o maior e menor salário.**

```javascript
db.funcionarios.aggregate([
  {
    $group: {
      _id: "$departamento_id",
      max: { $max: "$salario" },
      min: { $min: "$salario" },
      qtd: { $sum: 1 }
    }
  },
  { $match: { qtd: { $gt: 1 } } },
  { $project: { diferenca: { $subtract: ["$max", "$min"] }, max: 1, min: 1 } },
  { $sort: { diferenca: 1 } },
  { $limit: 1 },
  { $lookup: { from: "departamentos", localField: "_id", foreignField: "_id", as: "dep" } },
  { $unwind: "$dep" },
  { $project: { _id: 0, departamento: "$dep.nome", min: 1, max: 1, diferenca: 1 } }
]);
```

**8.5 Text Search: Encontre todos os produtos que contêm a palavra "Uniforme" no nome.**

```javascript
db.produtos.find({ nome: /Uniforme/i });
```

**8.6 Date Range: Encontre todas as vendas que ocorreram no segundo trimestre de 2023 (abril-junho).**

```javascript
db.vendas.find({
  data_venda: {
    $gte: new ISODate("2023-04-01T00:00:00.000Z"),
    $lt: new ISODate("2023-07-01T00:00:00.000Z")
  }
});
```

---

## Nível 9: Desafios Ninja

**9.1 Múltiplas Soluções: Encontre todos os funcionários cujo salário está entre $6.000 e $10.000. Resolva de 3 formas diferentes.**

```javascript
// Forma 1
db.funcionarios.find({
  salario: { $gte: NumberDecimal("6000.00"), $lte: NumberDecimal("10000.00") }
});

// Forma 2
db.funcionarios.find({
  $and: [
    { salario: { $gte: NumberDecimal("6000.00") } },
    { salario: { $lte: NumberDecimal("10000.00") } }
  ]
});

// Forma 3
db.funcionarios.find({
  $expr: {
    $and: [
      { $gte: ["$salario", NumberDecimal("6000.00")] },
      { $lte: ["$salario", NumberDecimal("10000.00")] }
    ]
  }
});
```

**9.2 Otimização de Query: Qual destas queries é mais eficiente para encontrar funcionários do departamento de Vendas com salário acima de $7.000? Por quê?**
- Opção A: `db.funcionarios.find({departamento_id: 8, salario: {$gt: NumberDecimal("7000.00")}})`
- Opção B: `db.funcionarios.find({salario: {$gt: NumberDecimal("7000.00")}}).filter(doc => doc.departamento_id == 8)`

A **Opção A** é mais eficiente porque aplica os dois filtros diretamente no servidor do MongoDB e aproveita o índice existente no campo `departamento_id` (`IXSCAN`), trazendo apenas os documentos necessários pela rede. Já na **Opção B**, o `.filter()` roda em JavaScript no cliente após o banco retornar todos os funcionários com salário maior que 7000, gerando tráfego de rede e processamento desnecessário.

**9.3 Data Quality: Encontre todos os funcionários que NÃO possuem email ou telefone cadastrado.**

```javascript
db.funcionarios.find({
  $or: [
    { email: { $in: [null, ""] } },
    { email: { $exists: false } },
    { telefone: { $in: [null, ""] } },
    { telefone: { $exists: false } }
  ]
});
```

**9.4 Desafio de Lógica Avançada: Crie uma query que encontre "funcionários solitários" - aqueles que são os únicos em seu cargo dentro de seu departamento.**

```javascript
db.funcionarios.aggregate([
  {
    $group: {
      _id: { dep: "$departamento_id", cargo: "$cargo_id" },
      total: { $sum: 1 },
      doc: { $first: "$$ROOT" }
    }
  },
  { $match: { total: 1 } },
  { $replaceRoot: { newRoot: "$doc" } },
  {
    $project: {
      _id: 0,
      nome: { $concat: ["$primeiro_nome", " ", "$sobrenome"] },
      departamento_id: 1,
      cargo_id: 1
    }
  }
]);
```

**9.5 Pipeline Complexo: Crie um relatório que mostre, para cada país: Nome do país, Número de escritórios, Número de departamentos, Número de funcionários e Receita total (soma dos salários + custo de suprimentos).**

```javascript
db.paises.aggregate([
  { $lookup: { from: "escritorios", localField: "_id", foreignField: "pais_id", as: "escs" } },
  { $lookup: { from: "departamentos", localField: "escs._id", foreignField: "escritorio_id", as: "deps" } },
  { $lookup: { from: "funcionarios", localField: "deps._id", foreignField: "departamento_id", as: "funcs" } },
  {
    $addFields: {
      suprimentos_all: {
        $reduce: {
          input: "$escs.suprimentos",
          initialValue: [],
          in: { $concatArrays: ["$$value", { $ifNull: ["$$this", []] }] }
        }
      }
    }
  },
  {
    $project: {
      _id: 0,
      pais: "$nome",
      escritorios: { $size: "$escs" },
      departamentos: { $size: "$deps" },
      funcionarios: { $size: "$funcs" },
      custo_total: {
        $add: [{ $sum: "$funcs.salario" }, { $sum: "$suprimentos_all.custo" }]
      }
    }
  }
]);
```

---

## Nível 10: Casos Práticos e Simulações

### Cenário 1: Expansão Internacional

**10.1 Crie o novo escritório "Momento Brasil" em São Paulo com suprimentos iniciais de sua escolha.**

```javascript
const ultEsc = db.escritorios.find().sort({ _id: -1 }).limit(1).next();
const ultSup = db.escritorios.aggregate([
  { $unwind: "$suprimentos" },
  { $group: { _id: null, max: { $max: "$suprimentos._id" } } }
]).next();

let supId = (ultSup ? ultSup.max : 0) + 1;

db.escritorios.insertOne({
  _id: ultEsc._id + 1,
  endereco: "Av. Paulista, 1000 - Momento Brasil",
  cep: "01310-100",
  cidade: "São Paulo",
  estado: "SP",
  pais_id: "BR",
  suprimentos: [
    { _id: supId++, nome: "Notebooks", quantidade: 10, custo: NumberDecimal("4500.00") },
    { _id: supId++, nome: "Monitores", quantidade: 10, custo: NumberDecimal("1200.00") }
  ]
});
```

**10.2 Crie um novo departamento "Operações LATAM" vinculado a este escritório.**

```javascript
const escBr = db.escritorios.findOne({ endereco: /Momento Brasil/i });
const ultDep = db.departamentos.find().sort({ _id: -1 }).limit(1).next();

db.departamentos.insertOne({
  _id: ultDep._id + 1,
  nome: "Operações LATAM",
  escritorio_id: escBr._id
});
```

**10.3 Contrate 5 novos funcionários para este departamento (você e 4 colegas de turma).**

```javascript
const depLatam = db.departamentos.findOne({ nome: "Operações LATAM" });
const cargo = db.cargos.findOne();
const ultFunc = db.funcionarios.find().sort({ _id: -1 }).limit(1).next();
let idFunc = ultFunc._id + 1;

const equipe = [
  { nome: "Ana", sobrenome: "Silva", email: "ana.latam@momento.com" },
  { nome: "Lucas", sobrenome: "Almeida", email: "lucas.almeida@momento.com" },
  { nome: "Mariana", sobrenome: "Souza", email: "mariana.souza@momento.com" },
  { nome: "Rafael", sobrenome: "Santos", email: "rafael.santos@momento.com" },
  { nome: "Beatriz", sobrenome: "Lima", email: "beatriz.lima@momento.com" }
].map(p => ({
  _id: idFunc++,
  primeiro_nome: p.nome,
  sobrenome: p.sobrenome,
  email: p.email,
  telefone: "+55 11 98888-0000",
  data_contratacao: new ISODate("2026-12-01T08:00:00.000Z"),
  salario: NumberDecimal("6000.00"),
  cargo_id: cargo._id,
  gerente_id: null,
  departamento_id: depLatam._id,
  dependentes: []
}));

db.funcionarios.insertMany(equipe);
```

### Cenário 2: Crise Financeira

**10.4 Identifique os 3 escritórios com maiores custos de suprimentos.**

```javascript
db.escritorios.aggregate([
  { $unwind: "$suprimentos" },
  {
    $group: {
      _id: "$_id",
      cidade: { $first: "$cidade" },
      custo_total: { $sum: "$suprimentos.custo" }
    }
  },
  { $sort: { custo_total: -1 } },
  { $limit: 3 }
]);
```

**10.5 Sugira onde cortar custos: liste suprimentos com quantidade acima de 50 unidades.**

```javascript
db.escritorios.aggregate([
  { $unwind: "$suprimentos" },
  { $match: { "suprimentos.quantidade": { $gt: 50 } } },
  {
    $project: {
      _id: 0,
      escritorio: "$cidade",
      suprimento: "$suprimentos.nome",
      quantidade: "$suprimentos.quantidade",
      custo: "$suprimentos.custo"
    }
  }
]);
```

**10.6 Calcule quanto a empresa economizaria se reduzisse 20% dos salários acima de $15.000 (apenas calcule, não execute).**

```javascript
db.funcionarios.aggregate([
  { $match: { salario: { $gt: NumberDecimal("15000.00") } } },
  {
    $group: {
      _id: null,
      economia_mensal: { $sum: { $multiply: ["$salario", NumberDecimal("0.20")] } }
    }
  },
  {
    $project: {
      _id: 0,
      economia_mensal: { $round: ["$economia_mensal", 2] },
      economia_anual: { $round: [{ $multiply: ["$economia_mensal", 12] }, 2] }
    }
  }
]);
```

### Cenário 3: Auditoria de Vendas

**10.7 Encontre vendas que não possuem vendedor associado.**

```javascript
db.vendas.find({
  $or: [{ funcionario_id: null }, { funcionario_id: { $exists: false } }]
});
```

**10.8 Verifique se há vendedores registrados nas vendas que não existem na coleção de funcionários.**

```javascript
db.vendas.aggregate([
  { $group: { _id: "$funcionario_id" } },
  { $lookup: { from: "funcionarios", localField: "_id", foreignField: "_id", as: "func" } },
  { $match: { func: { $size: 0 } } }
]);
```

**10.9 Identifique produtos que aparecem nas vendas mas com preços unitários muito diferentes entre transações (variação > 10%).**

```javascript
db.vendas.aggregate([
  { $lookup: { from: "produtos", localField: "produto_id", foreignField: "_id", as: "prod" } },
  { $unwind: "$prod" },
  { $addFields: { preco: { $ifNull: ["$preco_unitario", "$prod.preco_unitario"] } } },
  {
    $group: {
      _id: "$produto_id",
      produto: { $first: "$prod.nome" },
      min: { $min: "$preco" },
      max: { $max: "$preco" }
    }
  },
  { $match: { min: { $gt: 0 } } },
  {
    $addFields: {
      variacao: { $multiply: [{ $divide: [{ $subtract: ["$max", "$min"] }, "$min"] }, 100] }
    }
  },
  { $match: { variacao: { $gt: 10 } } }
]);
```

### Cenário 4: Relatório Executivo

**10.10 Crie UMA ÚNICA query de agregação que retorne: Total de funcionários, Custo total com salários, Número de departamentos, Número de escritórios, Receita total de vendas e Produto mais vendido.**

```javascript
db.funcionarios.aggregate([
  {
    $facet: {
      rh: [
        {
          $group: {
            _id: null,
            total_funcionarios: { $sum: 1 },
            custo_salarios: { $sum: "$salario" }
          }
        }
      ],
      departamentos: [
        { $limit: 1 },
        { $lookup: { from: "departamentos", pipeline: [{ $count: "total" }], as: "res" } },
        { $project: { total: { $arrayElemAt: ["$res.total", 0] } } }
      ],
      escritorios: [
        { $limit: 1 },
        { $lookup: { from: "escritorios", pipeline: [{ $count: "total" }], as: "res" } },
        { $project: { total: { $arrayElemAt: ["$res.total", 0] } } }
      ],
      vendas: [
        { $limit: 1 },
        {
          $lookup: {
            from: "vendas",
            pipeline: [
              { $lookup: { from: "produtos", localField: "produto_id", foreignField: "_id", as: "p" } },
              { $unwind: "$p" },
              { $group: { _id: null, total: { $sum: { $multiply: ["$quantidade", "$p.preco_unitario"] } } } }
            ],
            as: "res"
          }
        },
        { $project: { total: { $arrayElemAt: ["$res.total", 0] } } }
      ],
      mais_vendido: [
        { $limit: 1 },
        {
          $lookup: {
            from: "vendas",
            pipeline: [
              { $group: { _id: "$produto_id", qtd: { $sum: "$quantidade" } } },
              { $sort: { qtd: -1 } },
              { $limit: 1 },
              { $lookup: { from: "produtos", localField: "_id", foreignField: "_id", as: "p" } },
              { $unwind: "$p" },
              { $project: { _id: 0, nome: "$p.nome", qtd: 1 } }
            ],
            as: "res"
          }
        },
        { $project: { item: { $arrayElemAt: ["$res", 0] } } }
      ]
    }
  },
  {
    $project: {
      total_funcionarios: { $arrayElemAt: ["$rh.total_funcionarios", 0] },
      custo_total_salarios: { $arrayElemAt: ["$rh.custo_salarios", 0] },
      numero_departamentos: { $arrayElemAt: ["$departamentos.total", 0] },
      numero_escritorios: { $arrayElemAt: ["$escritorios.total", 0] },
      receita_total_vendas: { $arrayElemAt: ["$vendas.total", 0] },
      produto_mais_vendido: { $arrayElemAt: ["$mais_vendido.item", 0] }
    }
  }
]);
```