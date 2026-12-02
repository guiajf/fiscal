## Análise da situação fiscal de entes públicos

Utilizamos a biblioteca [*siconfipy*](https://github.com/aspeddro/siconfipy/), desenvolvida por [Pedro Castro](https://github.com/aspeddro), para extrair dados brutos oriundos do *Sistema de Informações Contábeis e Fiscais do Setor Público Brasileiro* – **Siconfi**.

### Documentos fiscais disponíveis no Siconfi

**Relatório de Gestão Fiscal (RGF):**
Um relatório que apresenta informações sobre a situação fiscal do ente, incluindo dívida pública, despesas com pessoal, entre outros aspectos.

**Relatório Resumido de Execução Orçamentária (RREO):**
Um relatório que apresenta a execução orçamentária do ente, contendo informações sobre receitas e despesas.

**Declaração de Contas Anuais (DCA):**
Um conjunto de tabelas de dados patrimoniais e orçamentários que deve ser preenchido e enviado ao Siconfi pelos entes da federação. Os dados da DCA são utilizados para a consolidação das contas públicas pela Secretaria do Tesouro Nacional. 


```python
import siconfipy
from siconfipy import get_fiscal, get_budget, br_cods, get_annual_acc
```


```python
rgf = get_fiscal(year=[2019,2020,2021,2022,2023,2024,2025], period=[1,2,3], cod=3169307, power= "E")
rgf = rgf[~rgf['conta'].str.contains('TOTAL|SALDO', regex=True, na=False)]
rgf
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>exercicio</th>
      <th>periodo</th>
      <th>periodicidade</th>
      <th>instituicao</th>
      <th>cod_ibge</th>
      <th>uf</th>
      <th>co_poder</th>
      <th>populacao</th>
      <th>anexo</th>
      <th>esfera</th>
      <th>rotulo</th>
      <th>coluna</th>
      <th>cod_conta</th>
      <th>conta</th>
      <th>valor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>2019</td>
      <td>1</td>
      <td>Q</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>E</td>
      <td>78913</td>
      <td>RGF-Anexo 01</td>
      <td>M</td>
      <td>Padrão</td>
      <td>&lt;MR-11&gt;</td>
      <td>DespesaComPessoalBruta</td>
      <td>DESPESA BRUTA COM PESSOAL (I)</td>
      <td>6,452,576.94</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2019</td>
      <td>1</td>
      <td>Q</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>E</td>
      <td>78913</td>
      <td>RGF-Anexo 01</td>
      <td>M</td>
      <td>Padrão</td>
      <td>&lt;MR-10&gt;</td>
      <td>DespesaComPessoalBruta</td>
      <td>DESPESA BRUTA COM PESSOAL (I)</td>
      <td>6,637,470.25</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2019</td>
      <td>1</td>
      <td>Q</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>E</td>
      <td>78913</td>
      <td>RGF-Anexo 01</td>
      <td>M</td>
      <td>Padrão</td>
      <td>&lt;MR-9&gt;</td>
      <td>DespesaComPessoalBruta</td>
      <td>DESPESA BRUTA COM PESSOAL (I)</td>
      <td>6,602,453.67</td>
    </tr>
    <tr>
      <th>3</th>
      <td>2019</td>
      <td>1</td>
      <td>Q</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>E</td>
      <td>78913</td>
      <td>RGF-Anexo 01</td>
      <td>M</td>
      <td>Padrão</td>
      <td>&lt;MR-8&gt;</td>
      <td>DespesaComPessoalBruta</td>
      <td>DESPESA BRUTA COM PESSOAL (I)</td>
      <td>6,214,865.73</td>
    </tr>
    <tr>
      <th>4</th>
      <td>2019</td>
      <td>1</td>
      <td>Q</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>E</td>
      <td>78913</td>
      <td>RGF-Anexo 01</td>
      <td>M</td>
      <td>Padrão</td>
      <td>&lt;MR-7&gt;</td>
      <td>DespesaComPessoalBruta</td>
      <td>DESPESA BRUTA COM PESSOAL (I)</td>
      <td>6,263,311.15</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>477</th>
      <td>2025</td>
      <td>3</td>
      <td>Q</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>E</td>
      <td>75313</td>
      <td>RGF-Anexo 06</td>
      <td>M</td>
      <td>Padrão</td>
      <td>% SOBRE A RCL AJUSTADA</td>
      <td>LimiteDefinidoPeloSenadoFederalParaOperacoesDe...</td>
      <td>Limite Definido pelo Senado Federal para Opera...</td>
      <td>16.00</td>
    </tr>
    <tr>
      <th>478</th>
      <td>2025</td>
      <td>3</td>
      <td>Q</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>E</td>
      <td>75313</td>
      <td>RGF-Anexo 06</td>
      <td>M</td>
      <td>Padrão</td>
      <td>VALOR ATÉ O QUADRIMESTRE DE REFERÊNCIA</td>
      <td>LimiteDefinidoPeloSenadoFederalParaOperacoesDe...</td>
      <td>Limite Definido pelo Senado Federal para Opera...</td>
      <td>25,422,898.59</td>
    </tr>
    <tr>
      <th>479</th>
      <td>2025</td>
      <td>3</td>
      <td>Q</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>E</td>
      <td>75313</td>
      <td>RGF-Anexo 06</td>
      <td>M</td>
      <td>Padrão</td>
      <td>% SOBRE A RCL AJUSTADA</td>
      <td>LimiteDefinidoPeloSenadoFederalParaOperacoesDe...</td>
      <td>Limite Definido pelo Senado Federal para Opera...</td>
      <td>7.00</td>
    </tr>
    <tr>
      <th>480</th>
      <td>2025</td>
      <td>3</td>
      <td>Q</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>E</td>
      <td>75313</td>
      <td>RGF-Anexo 06</td>
      <td>M</td>
      <td>Padrão</td>
      <td>RESTOS A PAGAR EMPENHADOS E NÃO LIQUIDADOS DO ...</td>
      <td>ValorTotalRestosAPagarDemonstrativoSimplificado</td>
      <td>Valor Total</td>
      <td>8,261,758.77</td>
    </tr>
    <tr>
      <th>481</th>
      <td>2025</td>
      <td>3</td>
      <td>Q</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>E</td>
      <td>75313</td>
      <td>RGF-Anexo 06</td>
      <td>M</td>
      <td>Padrão</td>
      <td>DISPONIBILIDADE DE CAIXA LÍQUIDA (APÓS A INSCR...</td>
      <td>ValorTotalRestosAPagarDemonstrativoSimplificado</td>
      <td>Valor Total</td>
      <td>40,383,276.05</td>
    </tr>
  </tbody>
</table>
<p>6406 rows × 15 columns</p>
</div>




```python
rgf.to_csv('rgf.csv', sep=';', index=False, encoding='utf-8-sig')
```


```python
rreo = get_budget(year=[2019,2020,2021,2022,2023,2024,2025], period=[1,2,3,4,5,6], cod=3169307)
rreo
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>exercicio</th>
      <th>demonstrativo</th>
      <th>periodo</th>
      <th>periodicidade</th>
      <th>instituicao</th>
      <th>cod_ibge</th>
      <th>uf</th>
      <th>populacao</th>
      <th>anexo</th>
      <th>esfera</th>
      <th>rotulo</th>
      <th>coluna</th>
      <th>cod_conta</th>
      <th>conta</th>
      <th>valor</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>2019</td>
      <td>RREO</td>
      <td>1</td>
      <td>B</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>78913</td>
      <td>RREO-Anexo 01</td>
      <td>M</td>
      <td>Padrão</td>
      <td>PREVISÃO INICIAL</td>
      <td>ReceitasExcetoIntraOrcamentarias</td>
      <td>RECEITAS (EXCETO INTRA-ORÇAMENTÁRIAS) (I)</td>
      <td>223,003,000.00</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2019</td>
      <td>RREO</td>
      <td>1</td>
      <td>B</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>78913</td>
      <td>RREO-Anexo 01</td>
      <td>M</td>
      <td>Padrão</td>
      <td>PREVISÃO ATUALIZADA (a)</td>
      <td>ReceitasExcetoIntraOrcamentarias</td>
      <td>RECEITAS (EXCETO INTRA-ORÇAMENTÁRIAS) (I)</td>
      <td>223,003,000.00</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2019</td>
      <td>RREO</td>
      <td>1</td>
      <td>B</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>78913</td>
      <td>RREO-Anexo 01</td>
      <td>M</td>
      <td>Padrão</td>
      <td>No Bimestre (b)</td>
      <td>ReceitasExcetoIntraOrcamentarias</td>
      <td>RECEITAS (EXCETO INTRA-ORÇAMENTÁRIAS) (I)</td>
      <td>23,344,772.35</td>
    </tr>
    <tr>
      <th>3</th>
      <td>2019</td>
      <td>RREO</td>
      <td>1</td>
      <td>B</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>78913</td>
      <td>RREO-Anexo 01</td>
      <td>M</td>
      <td>Padrão</td>
      <td>% (b/a)</td>
      <td>ReceitasExcetoIntraOrcamentarias</td>
      <td>RECEITAS (EXCETO INTRA-ORÇAMENTÁRIAS) (I)</td>
      <td>10.47</td>
    </tr>
    <tr>
      <th>4</th>
      <td>2019</td>
      <td>RREO</td>
      <td>1</td>
      <td>B</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>78913</td>
      <td>RREO-Anexo 01</td>
      <td>M</td>
      <td>Padrão</td>
      <td>Até o Bimestre (c)</td>
      <td>ReceitasExcetoIntraOrcamentarias</td>
      <td>RECEITAS (EXCETO INTRA-ORÇAMENTÁRIAS) (I)</td>
      <td>23,344,772.35</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>2807</th>
      <td>2025</td>
      <td>RREO</td>
      <td>6</td>
      <td>B</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>75313</td>
      <td>RREO-Anexo 14</td>
      <td>M</td>
      <td>Padrão</td>
      <td>Valor Apurado no Exercício</td>
      <td>ReceitaDeCapitalResultanteDaAlienacaoDeAtivosD...</td>
      <td>Receitas da Alienação de Ativos</td>
      <td>53.54</td>
    </tr>
    <tr>
      <th>2808</th>
      <td>2025</td>
      <td>RREO</td>
      <td>6</td>
      <td>B</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>75313</td>
      <td>RREO-Anexo 14</td>
      <td>M</td>
      <td>Padrão</td>
      <td>Saldo a Realizar</td>
      <td>ReceitaDeCapitalResultanteDaAlienacaoDeAtivosD...</td>
      <td>Receitas da Alienação de Ativos</td>
      <td>-53.54</td>
    </tr>
    <tr>
      <th>2809</th>
      <td>2025</td>
      <td>RREO</td>
      <td>6</td>
      <td>B</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>75313</td>
      <td>RREO-Anexo 14</td>
      <td>M</td>
      <td>Padrão</td>
      <td>Valor Apurado Até o Bimestre</td>
      <td>AplicacaoTotalDasDespesasComAcoesEServicosPubl...</td>
      <td>Despesas com Ações e Serviços Públicos de Saúd...</td>
      <td>49,804,826.86</td>
    </tr>
    <tr>
      <th>2810</th>
      <td>2025</td>
      <td>RREO</td>
      <td>6</td>
      <td>B</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>75313</td>
      <td>RREO-Anexo 14</td>
      <td>M</td>
      <td>Padrão</td>
      <td>% Mínimo a Aplicar no Exercício</td>
      <td>AplicacaoTotalDasDespesasComAcoesEServicosPubl...</td>
      <td>Despesas com Ações e Serviços Públicos de Saúd...</td>
      <td>15.00</td>
    </tr>
    <tr>
      <th>2811</th>
      <td>2025</td>
      <td>RREO</td>
      <td>6</td>
      <td>B</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>75313</td>
      <td>RREO-Anexo 14</td>
      <td>M</td>
      <td>Padrão</td>
      <td>% Aplicado Até o Bimestre</td>
      <td>AplicacaoTotalDasDespesasComAcoesEServicosPubl...</td>
      <td>Despesas com Ações e Serviços Públicos de Saúd...</td>
      <td>22.34</td>
    </tr>
  </tbody>
</table>
<p>88350 rows × 15 columns</p>
</div>




```python
rreo.to_csv('rreo.csv', sep=';', index=False, encoding='utf-8-sig')
```


```python
dca = get_annual_acc(year=[2019,2020,2021,2022,2023,2024,2025], cod=3169307)
dca
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>exercicio</th>
      <th>instituicao</th>
      <th>cod_ibge</th>
      <th>uf</th>
      <th>anexo</th>
      <th>rotulo</th>
      <th>coluna</th>
      <th>cod_conta</th>
      <th>conta</th>
      <th>valor</th>
      <th>populacao</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>2019</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>DCA-Anexo I-AB</td>
      <td>Padrão</td>
      <td>31/12/2019</td>
      <td>P1.0.0.0.0.00.00</td>
      <td>1.0.0.0.0.00.00 - Ativo</td>
      <td>203,312,117.89</td>
      <td>78913</td>
    </tr>
    <tr>
      <th>1</th>
      <td>2019</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>DCA-Anexo I-AB</td>
      <td>Padrão</td>
      <td>31/12/2019</td>
      <td>P1.1.0.0.0.00.00</td>
      <td>1.1.0.0.0.00.00 - Ativo Circulante</td>
      <td>134,298,430.55</td>
      <td>78913</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2019</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>DCA-Anexo I-AB</td>
      <td>Padrão</td>
      <td>31/12/2019</td>
      <td>P1.1.1.0.0.00.00</td>
      <td>1.1.1.0.0.00.00 - Caixa e Equivalentes de Caixa</td>
      <td>9,677,065.89</td>
      <td>78913</td>
    </tr>
    <tr>
      <th>3</th>
      <td>2019</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>DCA-Anexo I-AB</td>
      <td>Padrão</td>
      <td>31/12/2019</td>
      <td>P1.1.1.1.0.00.00</td>
      <td>1.1.1.1.0.00.00 - Caixa e Equivalentes de Caix...</td>
      <td>9,677,065.89</td>
      <td>78913</td>
    </tr>
    <tr>
      <th>4</th>
      <td>2019</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>DCA-Anexo I-AB</td>
      <td>Padrão</td>
      <td>31/12/2019</td>
      <td>P1.1.1.1.1.00.00</td>
      <td>1.1.1.1.1.00.00 - Caixa e Equivalentes de Caix...</td>
      <td>9,677,065.89</td>
      <td>78913</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>1562</th>
      <td>2025</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>DCA-Anexo I-HI</td>
      <td>Padrão</td>
      <td>31/12/2025</td>
      <td>P4.9.9.6.0.00.00</td>
      <td>4.9.9.6.0.00.00 - Indenizações, Restituições e...</td>
      <td>1,978,995.74</td>
      <td>75313</td>
    </tr>
    <tr>
      <th>1563</th>
      <td>2025</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>DCA-Anexo I-HI</td>
      <td>Padrão</td>
      <td>31/12/2025</td>
      <td>P4.9.9.6.1.00.00</td>
      <td>4.9.9.6.1.00.00 - Indenizações, Restituições e...</td>
      <td>1,978,995.74</td>
      <td>75313</td>
    </tr>
    <tr>
      <th>1564</th>
      <td>2025</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>DCA-Anexo I-HI</td>
      <td>Padrão</td>
      <td>31/12/2025</td>
      <td>P4.9.9.9.0.00.00</td>
      <td>4.9.9.9.0.00.00 - Variações Patrimoniais Aumen...</td>
      <td>3,854,012.04</td>
      <td>75313</td>
    </tr>
    <tr>
      <th>1565</th>
      <td>2025</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>DCA-Anexo I-HI</td>
      <td>Padrão</td>
      <td>31/12/2025</td>
      <td>P4.9.9.9.1.00.00</td>
      <td>4.9.9.9.1.00.00 - Variações Patrimoniais Aumen...</td>
      <td>3,854,012.04</td>
      <td>75313</td>
    </tr>
    <tr>
      <th>1566</th>
      <td>2025</td>
      <td>Prefeitura Municipal de Três Corações - MG</td>
      <td>3169307</td>
      <td>MG</td>
      <td>DCA-Anexo I-HI</td>
      <td>Padrão</td>
      <td>31/12/2025</td>
      <td>ResultadoPatrimonialDoPeriodo</td>
      <td>Resultado Patrimonial do Período</td>
      <td>119,943,739.10</td>
      <td>75313</td>
    </tr>
  </tbody>
</table>
<p>10928 rows × 11 columns</p>
</div>




```python

```


```python
dca.to_csv('dca.csv', sep=';', index=False, encoding='utf-8-sig')
```

### Primeiro, estruturamos a análise

Analisamos o município de Três Corações/MG, com base no Manual de Análise Fiscal 2026.

O Manual (seção 2.1) exige que os dados sejam apurados conforme MCASP/MDF; a integridade numérica é pré-requisito.


```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.lines import Line2D
import seaborn as sns
from matplotlib.ticker import FuncFormatter
import ipywidgets as widgets
from IPython.display import display
import re

# Configuração de estilo consistente (não redefinir depois)
sns.set_theme(style="whitegrid", palette="husl")
plt.rcParams['figure.figsize'] = (12, 7)

def millions(x, pos):
    return 'R$%1.0fM' % (x * 1e-6)

formatter = FuncFormatter(millions)
pd.options.display.float_format = '{:,.2f}'.format

# Carregar dados e garantir tipos numéricos (o CSV pode trazer strings)
rgf = pd.read_csv('rgf.csv', sep=';')
rreo = pd.read_csv('rreo.csv', sep=';')
dca = pd.read_csv('dca.csv', sep=';')

for df in (rgf, rreo, dca):
    df['valor'] = pd.to_numeric(df['valor'], errors='coerce')
    df['exercicio'] = pd.to_numeric(df['exercicio'], errors='coerce').astype('Int64')
```

## Análise Temporal

### Evolução do Balanço Patrimonial


```python
# Configurações iniciais
plt.style.use('seaborn-v0_8')
plt.rcParams['figure.figsize'] = (12, 7)

# Filtrar e preparar os dados
balanco = dca[dca['conta'].str.contains('Ativo|Passivo|Patrimônio', case=False, regex=True)]
balanco_pivot = balanco.pivot_table(index='exercicio', columns='conta', values='valor', aggfunc='sum')

# Definir contas padrão para seleção automática
contas_padrao = [
    '1.0.0.0.0.00.00 - Ativo',
    '1.1.0.0.0.00.00 - Ativo Circulante',
    '1.2.0.0.0.00.00 - Ativo não Circulante',
    '2.0.0.0.0.00.00 - Passivo e Patrimônio Liquido',
    '2.1.0.0.0.00.00 - Passivo Circulante',
    '2.2.0.0.0.00.00 - Passivo Não-Circulante',
    '2.3.0.0.0.00.00 - Patrimônio Liquido'
]

# Filtrar apenas contas existentes nos dados
contas_selecao_padrao = [c for c in contas_padrao if c in balanco_pivot.columns]

# Criar widgets interativos
contas_disponiveis = balanco_pivot.columns.tolist()

# Widget de pesquisa
search_box = widgets.Combobox(
    placeholder='Digite para pesquisar contas...',
    options=contas_disponiveis,
    description='Pesquisar:',
    ensure_option=True,
    layout={'width': '400px'}
)

# Widget de seleção múltipla
contas_selecionadas = widgets.SelectMultiple(
    options=contas_disponiveis,
    value=contas_selecao_padrao,
    description='Contas selecionadas:',
    disabled=False,
    layout={'width': '400px', 'height': '150px'}
)

# Botão para adicionar conta pesquisada
btn_adicionar = widgets.Button(description='Adicionar conta pesquisada')

def adicionar_conta(b):
    if search_box.value and search_box.value in contas_disponiveis:
        current = list(contas_selecionadas.value)
        if search_box.value not in current:
            current.append(search_box.value)
            contas_selecionadas.value = current

btn_adicionar.on_click(adicionar_conta)

tipo_visualizacao = widgets.RadioButtons(
    options=['Linhas', 'Área'],
    description='Visualização:',
    disabled=False
)

# Função para atualizar o gráfico
def update_plot(contas, visualizacao):
    plt.figure(figsize=(14, 8))
    
    if not contas:
        plt.text(0.5, 0.5, 'Selecione pelo menos uma conta', 
                ha='center', va='center', fontsize=12)
        plt.axis('off')
    else:
        dados_plot = balanco_pivot[list(contas)]
        
        if visualizacao == 'Linhas':
            for col in dados_plot.columns:
                plt.plot(dados_plot.index.astype(str), dados_plot[col]/1e6, 
                        label=col, marker='o', linewidth=2.5)
        else:
            plt.stackplot(dados_plot.index.astype(str), 
                        [dados_plot[col]/1e6 for col in dados_plot.columns],
                        labels=dados_plot.columns,
                        alpha=0.7)
        
        plt.title('Evolução do Balanço Patrimonial (2019-2025)', pad=20)
        plt.ylabel('Valor (R$ milhões)')
        plt.xlabel('Ano')
        plt.grid(True, linestyle='--', alpha=0.7)
        #plt.gca().yaxis.set_major_formatter(formatter)
        plt.legend(bbox_to_anchor=(1.05, 1), loc='upper left')
    
    plt.tight_layout()
    plt.show()

# Criar saída interativa
out = widgets.interactive_output(update_plot, {
    'contas': contas_selecionadas,
    'visualizacao': tipo_visualizacao
})

# Organizar e exibir a interface
display(widgets.VBox([
    widgets.HTML("<h3>Análise do Balanço Patrimonial</h3>"),
    widgets.HBox([
        widgets.VBox([
            search_box,
            btn_adicionar,
            tipo_visualizacao
        ]),
        contas_selecionadas
    ]),
    out
]))
```


    VBox(children=(HTML(value='<h3>Análise do Balanço Patrimonial</h3>'), HBox(children=(VBox(children=(Combobox(v…


### Evolução de Receitas e Despesas

O Manual (seção 2.2.2 e 2.2.3) define que receitas e despesas orçamentárias seguem MCASP/MDF; a despesa orçamentária é a empenhada, não a paga.


```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# Receitas ---
receitas = rreo[
    (rreo['anexo'] == 'RREO-Anexo 01') &
    (rreo['coluna'].str.contains(r'Até o Bimestre', case=False, na=False)) &
    (rreo['conta'].str.fullmatch(
        r'RECEITAS \(EXCETO INTRA-ORÇAMENTÁRIAS\)\s*\(I\)',
        case=False, na=False)) &
    (rreo['periodo'] == 6)
].copy()

# Despesas (rótulo real: VIII) ---
despesas = rreo[
    (rreo['anexo'] == 'RREO-Anexo 01') &
    (rreo['coluna'].str.contains(
        r'DESPESAS EMPENHADAS ATÉ O BIMESTRE', case=False, na=False)) &
    (rreo['conta'].str.fullmatch(
        r'DESPESAS \(EXCETO INTRA-ORÇAMENTÁRIAS\)\s*\(VIII\)',
        case=False, na=False)) &
    (rreo['periodo'] == 6)
].copy()

# Fallback: se o rótulo variar, tentar VIII ou II ---
if despesas.empty:
    print("ATENÇÃO: '(VIII)' não encontrado. Tentando '(II)'...")
    despesas = rreo[
        (rreo['anexo'] == 'RREO-Anexo 01') &
        (rreo['coluna'].str.contains(
            r'DESPESAS EMPENHADAS ATÉ O BIMESTRE', case=False, na=False)) &
        (rreo['conta'].str.fullmatch(
            r'DESPESAS \(EXCETO INTRA-ORÇAMENTÁRIAS\)\s*\(II\)',
            case=False, na=False)) &
        (rreo['periodo'] == 6)
    ].copy()

# Agregação alinhada ---
rec_agg = receitas.groupby('exercicio')['valor'].max()
desp_agg = despesas.groupby('exercicio')['valor'].max()

anos = sorted(set(rec_agg.index) | set(desp_agg.index))
rec_agg = rec_agg.reindex(anos, fill_value=0)
desp_agg = desp_agg.reindex(anos, fill_value=0)

# Gráfico ---
x = np.arange(len(anos))

plt.figure(figsize=(12, 6))
plt.plot(x, rec_agg/1e6, label='Receitas (arrecadadas)', marker='o', linewidth=2.5)
plt.plot(x, desp_agg/1e6, label='Despesas (empenhadas)', marker='o', linewidth=2.5)

plt.fill_between(x, rec_agg/1e6, desp_agg/1e6,
                 where=(rec_agg.values > desp_agg.values),
                 interpolate=True, alpha=0.25, label='Superávit')
plt.fill_between(x, rec_agg/1e6, desp_agg/1e6,
                 where=(rec_agg.values <= desp_agg.values),
                 interpolate=True, alpha=0.25, color='red', label='Déficit')

plt.xticks(x, [str(a) for a in anos])
plt.title('Evolução de Receitas vs Despesas (RREO Anexo 01)')
plt.ylabel('Valor (R$ milhões)')
plt.xlabel('Ano')
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.show()
```


    
![png](output_18_0.png)
    


### Trajetória da Dívida Pública


```python


# Base do Anexo 02 
base02 = rgf[
    rgf['anexo'].astype(str).str.contains('Anexo 02', case=False, na=False)
].copy()

# Função de extração (mesma da célula de Indicadores)
def extrair_saldo_anexo02(regex_conta):
    """Extrai o saldo do exercício corrente de uma conta do RGF Anexo 02.
    Tenta: (a) 'Saldo do exercício corrente'; (b) 'Até o 3º Quadrimestre'; (c) qualquer."""
    for regex_col in [
        r'Saldo do exerc[ií]cio corrente|SALDO DO EXERC[IÍ]CIO CORRENTE',
        r'Até o 3º Quadrimestre',
        r'.*',
    ]:
        sel = base02[
            (base02['periodo'] == 3) &
            (base02['coluna'].astype(str).str.contains(regex_col, case=False, na=False)) &
            (base02['conta'].astype(str).str.contains(regex_conta, case=False, na=False))
        ]
        if not sel.empty:
            return sel.groupby('exercicio')['valor'].max()
    # Fallback final: sem filtro de período
    sel = base02[
        (base02['conta'].astype(str).str.contains(regex_conta, case=False, na=False))
    ]
    if sel.empty:
        print(f"  ATENÇÃO: nenhuma linha para '{regex_conta}'.")
        return pd.Series(dtype=float)
    return sel.groupby('exercicio')['valor'].max()

# Extrair DC bruta e DCL (rótulos reais)
dc_bruta = extrair_saldo_anexo02(r'DÍVIDA CONSOLIDADA\s*-\s*DC\s*\(I\)')
dcl      = extrair_saldo_anexo02(r'DÍVIDA CONSOLIDADA LÍQUIDA\s*\(DCL\)')

# Fallback explícito para DC, caso o regex principal falhe
if dc_bruta.empty:
    print("Fallback: tentando 'DÍVIDA CONSOLIDADA' sem 'LÍQUIDA'...")
    dc_bruta = extrair_saldo_anexo02(r'DÍVIDA CONSOLIDADA(?!\s*LÍQUIDA)')

print("\nDC bruta extraída (R$):")
print(dc_bruta)
print("\nDCL extraída (R$):")
print(dcl)

# Alinhar anos
anos = sorted(set(dc_bruta.index) | set(dcl.index))
dc_bruta = dc_bruta.reindex(anos, fill_value=0)
dcl      = dcl.reindex(anos, fill_value=0)

# Gráfico
fig, ax = plt.subplots(figsize=(12, 6))

# Linha DC bruta (azul)
if not dc_bruta.empty and dc_bruta.sum() > 0:
    ax.plot(dc_bruta.index.astype(str), dc_bruta/1e6,
            marker='o', label='Dívida Consolidada Bruta (DC)',
            linewidth=2.5, color='#0072B2')
    # Rótulos de valor
    for x, y in zip(dc_bruta.index.astype(str), dc_bruta.values/1e6):
        ax.annotate(f'{y:.1f}M', (x, y), textcoords='offset points',
                    xytext=(0, 8), ha='center', fontsize=8, color='#0072B2')
else:
    ax.text(0.5, 0.5, 'DC bruta não disponível no Siconfi',
            transform=ax.transAxes, ha='center', va='center',
            fontsize=11, color='gray', style='italic')

# Linha DCL (laranja)
if not dcl.empty and dcl.sum() > 0:
    ax.plot(dcl.index.astype(str), dcl/1e6,
            marker='s', label='Dívida Consolidada Líquida (DCL)',
            linewidth=2.5, color='#D55E00')
    for x, y in zip(dcl.index.astype(str), dcl.values/1e6):
        ax.annotate(f'{y:.1f}M', (x, y), textcoords='offset points',
                    xytext=(0, -14), ha='center', fontsize=8, color='#D55E00')

ax.set_title('Trajetória da Dívida Consolidada (RGF Anexo 02)')
ax.set_ylabel('Valor (R$ milhões)')
ax.set_xlabel('Ano')
ax.legend(loc='upper left')
ax.grid(True, linestyle='--', alpha=0.6)
plt.tight_layout()
plt.show()
```

    
    DC bruta extraída (R$):
    exercicio
    2019   14,591,827.85
    2020   12,650,479.49
    2021    9,365,141.45
    2022    4,814,293.15
    2023   48,242,503.77
    2024   32,180,347.69
    2025   34,619,038.27
    Name: valor, dtype: float64
    
    DCL extraída (R$):
    exercicio
    2019     7,448,283.95
    2020     2,734,200.64
    2021   -14,410,762.57
    2022   -16,492,908.32
    2023    66,097,109.37
    2024    52,585,944.34
    2025     1,282,177.67
    Name: valor, dtype: float64



    
![png](output_20_1.png)
    


### Valores não integrantes da Dívida Consolidada


```python
divida = rgf[(rgf['anexo'].str.contains('Anexo 02')) & 
             (rgf['coluna'].str.contains('Até o 3º')) &
             ((rgf['conta'].str.contains('Passivo Atuarial', case=True)) |
              (rgf['conta'].str.contains('RP Não-Processados', case=True)))]

divida_agg = divida.pivot_table(index='exercicio', columns='conta', values='valor', aggfunc='sum')

plt.figure(figsize=(12, 6))
divida_agg.plot(kind='bar', stacked=True, ax=plt.gca())
plt.title('Valores não integrantes da Dívida Consolidada (2019-2025)')
plt.ylabel('Valor (R$)')
plt.xlabel('Ano')
plt.gca().yaxis.set_major_formatter(formatter)
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```


    
![png](output_22_0.png)
    


### Precatórios

O Manual (seção 2.2.6.2) trata precatórios como componente do passivo (dívida).


```python
base02 = rgf[rgf['anexo'].astype(str).str.contains('Anexo 02', case=False, na=False)].copy()

precatorios = base02[
    (base02['periodo'] == 3) &
    (base02['coluna'].astype(str).str.contains(
        r'Saldo do exerc[ií]cio corrente|SALDO DO EXERC[IÍ]CIO CORRENTE|Até o 3º',
        case=False, na=False)) &
    (base02['conta'].astype(str).str.contains('Precatór', case=False, na=False))
].copy()

# Fallback: se vazio, afrouxar a coluna (usar qualquer saldo do exercício corrente)
if precatorios.empty:
    print("\nATENÇÃO: filtro estrito vazio. Tentando fallback só por 'Precatór' + periodo 3...")
    precatorios = base02[
        (base02['periodo'] == 3) &
        (base02['conta'].astype(str).str.contains('Precatór', case=False, na=False))
    ].copy()

if precatorios.empty:
    raise ValueError(
        "Nenhuma linha de Precatórios encontrada no RGF Anexo 02 com periodo=3. "
        "Verifique os rótulos impressos acima e ajuste o filtro."
    )

# Precatórios são passivo: usar módulo do valor (estoque)
precatorios['valor_estoque'] = precatorios['valor'].abs()

# Pivot seguro: max evita duplicação; fillna(0) evita NaN no gráfico
prec_agg = (
    precatorios
    .pivot_table(index='exercicio', columns='conta',
                 values='valor_estoque', aggfunc='max')
    .fillna(0)
)

# Garantir que há dados numéricos
if prec_agg.empty or prec_agg.select_dtypes(include='number').shape[1] == 0:
    raise ValueError("prec_agg sem dados numéricos. Inspecione 'precatorios' acima.")

print("\nPrecatórios agregados (R$):")
print(prec_agg)

# Gráfico ---
plt.figure(figsize=(12, 6))
prec_agg.plot(kind='bar', stacked=True, ax=plt.gca())
plt.title('Precatórios — saldo do exercício corrente (RGF Anexo 02)')
plt.ylabel('Valor (R$)')
plt.xlabel('Ano')
plt.gca().yaxis.set_major_formatter(formatter)
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```

    
    Precatórios agregados (R$):
    conta      Precatórios Anteriores a 05/05/2000  \
    exercicio                                        
    2019                                273,612.45   
    2020                                266,079.36   
    2021                                266,468.97   
    2022                                 92,036.55   
    2023                                562,925.10   
    2025                                      0.00   
    
    conta      Precatórios Posteriores a 05/05/2000 (Não incluídos na DC)  \
    exercicio                                                               
    2019                                              146,921.61            
    2020                                              119,377.72            
    2021                                              119,377.72            
    2022                                            2,085,104.50            
    2023                                              168,625.54            
    2025                                            8,361,965.25            
    
    conta      Precatórios Posteriores a 05/05/2000 (inclusive) Vencidos e Não Pagos  
    exercicio                                                                         
    2019                                               27,900.82                      
    2020                                              750,538.00                      
    2021                                               30,133.41                      
    2022                                                    0.00                      
    2023                                              134,050.28                      
    2025                                                    0.00                      



    
![png](output_24_1.png)
    


### Restos a Pagar Processados

Conforme Manual (seção 2.2.6.2), RAP processados são dedução para fins de DCL; plotar como valor positivo (módulo) evita confusão visual e reflete a natureza de dedução.


```python
# Filtro tolerante do anexo ---
base02 = rgf[
    rgf['anexo'].astype(str).str.contains('Anexo 02', case=False, na=False)
].copy()

# --- 2. Filtro estrito (com tolerância de acentuação/capitalização) ---
rap = base02[
    (base02['periodo'] == 3) &
    (base02['coluna'].astype(str).str.contains(
        r'Saldo do exerc[ií]cio corrente|SALDO DO EXERC[IÍ]CIO CORRENTE|Até o 3º',
        case=False, na=False)) &
    (base02['conta'].astype(str).str.contains(
        r'Restos a Pagar Processados', case=False, na=False))
].copy()

# Fallback: se vazio, afrouxar a coluna ---
if rap.empty:
    print("\nATENÇÃO: filtro estrito vazio. Tentando fallback só por 'Restos a Pagar Processados' + periodo 3...")
    rap = base02[
        (base02['periodo'] == 3) &
        (base02['conta'].astype(str).str.contains(
            r'Restos a Pagar Processados', case=False, na=False))
    ].copy()

if rap.empty:
    raise ValueError(
        "Nenhuma linha de 'Restos a Pagar Processados' encontrada no RGF Anexo 02 com periodo=3. "
        "Verifique os rótulos impressos acima e ajuste o filtro."
    )

# RAP processados são dedução da DCL: reportar em módulo
rap['valor_deducao'] = rap['valor'].abs()

# Pivot seguro + reindex para garantir todos os anos
rap_agg = (
    rap.pivot_table(index='exercicio', columns='conta',
                    values='valor_deducao', aggfunc='max')
    .fillna(0)
)

todos_anos = sorted(rgf['exercicio'].dropna().unique())
rap_agg = rap_agg.reindex(todos_anos, fill_value=0)

# Garantir que há dados numéricos
if rap_agg.empty or rap_agg.select_dtypes(include='number').shape[1] == 0:
    raise ValueError("rap_agg sem dados numéricos. Inspecione 'rap' acima.")

print("\nRestos a Pagar Processados agregados (R$):")
print(rap_agg)

# Formatter adequado (R$ mil / R$ milhões)
def format_brl(x, pos=None):
    if abs(x) >= 1e6:
        return f'R${x/1e6:,.1f}M'
    elif abs(x) >= 1e3:
        return f'R${x/1e3:,.0f}K'
    else:
        return f'R${x:,.0f}'

formatter_fino = FuncFormatter(format_brl)

# Gráfico com rótulos de valor
fig, ax = plt.subplots(figsize=(14, 7))
rap_agg.plot(kind='bar', stacked=True, ax=ax, color='#E69F00', width=0.75)

# Rotular cada segmento
for container in ax.containers:
    for rect in container:
        h = rect.get_height()
        if h > 0:
            ax.annotate(
                format_brl(h),
                (rect.get_x() + rect.get_width()/2, rect.get_y() + h/2),
                ha='center', va='center',
                fontsize=8, color='white', fontweight='bold'
            )

# Rotular total no topo
totais = rap_agg.sum(axis=1)
for i, (ano, total) in enumerate(totais.items()):
    if total > 0:
        ax.annotate(
            f'Total: {format_brl(total)}',
            (i, total),
            ha='center', va='bottom',
            fontsize=9, fontweight='bold', color='black'
        )
    else:
        ax.annotate('sem dados', (i, 0),
                    ha='center', va='bottom', fontsize=8,
                    color='gray', style='italic')

ax.set_title('Restos a Pagar Processados — dedução da DCL (RGF Anexo 02)')
ax.set_ylabel('Valor (R$)')
ax.set_xlabel('Ano')
ax.yaxis.set_major_formatter(formatter_fino)
ax.set_xticklabels([str(a) for a in rap_agg.index], rotation=45)
ax.legend(title='Conta', bbox_to_anchor=(1.02, 1), loc='upper left')
ax.grid(True, axis='y', linestyle='--', alpha=0.6)
plt.tight_layout()
plt.show()
```

    
    Restos a Pagar Processados agregados (R$):
    conta      (-) Restos a Pagar Processados
    exercicio                                
    2019                         2,487,120.41
    2020                           789,527.73
    2021                         2,391,407.83
    2022                         4,823,397.79
    2023                        21,966,618.44
    2024                        26,475,920.23
    2025                        14,358,072.88



    
![png](output_26_1.png)
    


## Indicadores Fiscais

### Despesa de Pessoal vs Receita Corrente Líquida

O Manual (seção 2.2.2.1.2 "Deduções da RCL") e a LRF (art. 19-20) definem que a RCL é base para o limite de DTP. O RGF Anexo 06 já traz a coluna % (a/b) calculada; recalcular com filtros genéricos introduz erro. O limite de 54% é para o Poder Executivo municipal; para o Legislativo é 6%, e para Estados 60%/3%. 


```python
base_rgf06 = rgf[
    (rgf['anexo'] == 'RGF-Anexo 06') &
    (rgf['periodo'] == 3) &
    (rgf['coluna'].str.contains('VALOR|Valor', case=False, na=False))
].copy()

# DTP: conta específica
pessoal = base_rgf06[
    base_rgf06['conta'].str.fullmatch(r'Despesa Total com Pessoal\s*-\s*DTP', case=False, na=False)
].copy()

# RCL: conta específica
rcl = base_rgf06[
    base_rgf06['conta'].str.fullmatch(r'Receita Corrente Líquida', case=False, na=False)
].copy()

# Se vazio, listar contas disponíveis para diagnóstico
if pessoal.empty or rcl.empty:
    print("Contas disponíveis no Anexo 06:")
    print(base_rgf06['conta'].unique())

# Agregar por ano (max evita duplicação)
pessoal_agg = pessoal.groupby('exercicio')['valor'].max()
rcl_agg = rcl.groupby('exercicio')['valor'].max()

# Calcular % DTP/RCL
relacao = (pessoal_agg / rcl_agg * 100).dropna()

# Gráfico 1: % DTP/RCL com limite LRF (54% para Executivo municipal)
fig, ax = plt.subplots(figsize=(10, 6))
bars = ax.bar(relacao.index.astype(str), relacao.values,
              color=['#D55E00' if v > 54 else '#0072B2' for v in relacao.values])
ax.axhline(y=54, color='red', linestyle='--', linewidth=2, label='Limite LRF (54%)')
for i, v in enumerate(relacao.values):
    ax.text(i, v + 0.5, f'{v:.1f}%', ha='center', fontsize=9, fontweight='bold')
ax.set_title('Despesa Total com Pessoal / RCL (%) — RGF Anexo 06')
ax.set_ylabel('Percentual (%)')
ax.set_xlabel('Ano')
ax.legend()
ax.grid(True, axis='y')
plt.tight_layout()
plt.show()


```


    
![png](output_29_0.png)
    



```python
# Gráfico 2: RCL vs DTP (barras empilhadas)
df = pd.DataFrame({
    'Despesa com Pessoal': pessoal_agg,
    'Demais Receitas (RCL - DTP)': rcl_agg - pessoal_agg
}).dropna()

fig, ax = plt.subplots(figsize=(14, 8))
df.plot(kind='bar', stacked=True, color=['#0072B2', '#E69F00'], ax=ax)
ax.set_title('RCL vs Despesa Total com Pessoal (RGF Anexo 06)')
ax.set_ylabel('Valor (R$)')
ax.set_xlabel('Ano')
ax.yaxis.set_major_formatter(formatter)
ax.set_xticklabels(df.index.astype(str), rotation=45)

# Anotar valores e linha de limite por ano
for i, (idx, row) in enumerate(df.iterrows()):
    if row['Despesa com Pessoal'] > 0:
        ax.text(i, row['Despesa com Pessoal']/2,
                f'{row["Despesa com Pessoal"]/1e6:.1f}M',
                ha='center', va='center', fontsize=8, color='white', fontweight='bold')
    if row['Demais Receitas (RCL - DTP)'] > 0:
        ax.text(i, row['Despesa com Pessoal'] + row['Demais Receitas (RCL - DTP)']/2,
                f'{row["Demais Receitas (RCL - DTP)"]/1e6:.1f}M',
                ha='center', va='center', fontsize=8, color='white', fontweight='bold')
    # Linha de 54% da RCL deste ano
    limite = rcl_agg.loc[idx] * 0.54
    ax.plot([i - 0.4, i + 0.4], [limite, limite], color='red', linestyle='--', linewidth=2)

legend_barras = [
    plt.Rectangle((0,0),1,1, facecolor='#0072B2', label='Despesa com Pessoal'),
    plt.Rectangle((0,0),1,1, facecolor='#E69F00', label='RCL - DTP')
]
leg1 = ax.legend(handles=legend_barras, loc='upper left')
ax.add_artist(leg1)
ax.legend(handles=[Line2D([0],[0], color='red', linestyle='--', linewidth=2,
                          label='Limite 54% da RCL (LRF art. 20)')], loc='upper center')
plt.tight_layout()
plt.show()
```


    
![png](output_30_0.png)
    


### Liquidez e Capacidade de Pagamento

O Manual (seção 2.2.4.1 "Disponibilidade de Caixa") e o MCASP definem o plano de contas; usar cod_conta evita capturar subcontas ou descrições que contenham o termo.


```python
# Usar cod_conta exato do plano de contas (MCASP)
ativo_circ = dca[dca['cod_conta'] == 'P1.1.0.0.0.00.00']
passivo_circ = dca[dca['cod_conta'] == 'P2.1.0.0.0.00.00']

if ativo_circ.empty:
    ativo_circ = dca[dca['conta'].str.fullmatch(r'1\.1\.0\.0\.0\.00\.00 - Ativo Circulante', case=False, na=False)]
if passivo_circ.empty:
    passivo_circ = dca[dca['conta'].str.fullmatch(r'2\.1\.0\.0\.0\.00\.00 - Passivo Circulante', case=False, na=False)]

liquidez = (ativo_circ.groupby('exercicio')['valor'].max() /
            passivo_circ.groupby('exercicio')['valor'].max()).dropna()

plt.figure(figsize=(10, 6))
plt.plot(liquidez.index.astype(str), liquidez.values, marker='o', linewidth=2.5)
plt.axhline(y=1, color='red', linestyle='--', label='Limite de Solvência (LC = 1)')
plt.title('Índice de Liquidez Corrente (DCA)')
plt.ylabel('Ativo Circulante / Passivo Circulante')
plt.xlabel('Ano')
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.show()
```


    
![png](output_32_0.png)
    


## Análise Setorial

### Composição das Receitas

O Manual (seção 2.2.2.1) e o MDF definem as categorias econômicas de receita.


```python
categorias_macro = {
    'Receitas Tributárias': r'RECEITAS TRIBUTÁRIAS',
    'Contribuições': r'CONTRIBUIÇÕES',
    'Receitas Patrimoniais': r'RECEITA PATRIMONIAL',
    'Receitas Agropecuárias': r'RECEITA AGROPECUÁRIA',
    'Receitas Industriais': r'RECEITA INDUSTRIAL',
    'Receitas de Serviços': r'RECEITAS DE SERVIÇOS',
    'Transferências Correntes': r'TRANSFERÊNCIAS CORRENTES',
    'Outras Receitas Correntes': r'OUTRAS RECEITAS CORRENTES',
    'Operações de Crédito': r'OPERAÇÕES DE CRÉDITO',
    'Alienação de Bens': r'ALIENAÇÃO DE BENS',
    'Amortização de Empréstimos': r'AMORTIZAÇÃO DE EMPRÉSTIMOS',
    'Transferências de Capital': r'TRANSFERÊNCIAS DE CAPITAL',
    'Outras Receitas de Capital': r'OUTRAS RECEITAS DE CAPITAL',
}

base_rec = rreo[
    (rreo['anexo'] == 'RREO-Anexo 01') &
    (rreo['coluna'].str.contains('Até o Bimestre', case=False, na=False)) &
    (rreo['periodo'] == 6)
].copy()

linhas = []
for categoria, padrao in categorias_macro.items():
    sel = base_rec[base_rec['conta'].str.fullmatch(padrao, case=False, na=False)]
    if not sel.empty:
        serie = sel.groupby('exercicio')['valor'].max()
        serie.name = categoria
        linhas.append(serie)

receitas_macro = pd.concat(linhas, axis=1).fillna(0)

plt.figure(figsize=(12, 6))
receitas_macro.plot(kind='bar', stacked=True, ax=plt.gca())
plt.title('Composição das Receitas por Categoria Econômica (RREO Anexo 01)')
plt.ylabel('Valor (R$)')
plt.xlabel('Ano')
plt.gca().yaxis.set_major_formatter(formatter)
plt.xticks(rotation=45)
plt.legend(title='Categoria', bbox_to_anchor=(1.05, 1), loc='upper left')
plt.tight_layout()
plt.show()
```


    
![png](output_35_0.png)
    


### Distribuição das Despesas por Função

No Anexo 02, a coluna de despesa por função é a empenhada. O Manual (seção 2.2.3, conceitos MCASP/MDF) estabelece que a despesa orçamentária é a empenhada; usar "liquidada" ou "paga" distorce a análise funcional.


```python
# Filtro tolerante do anexo e da coluna
base_func = rreo[
    (rreo['anexo'].astype(str).str.contains('Anexo 02', case=False, na=False)) &
    (rreo['periodo'] == 6) &
    (rreo['coluna'].astype(str).str.contains(
        r'DESPESAS EMPENHADAS ATÉ O BIMESTRE', case=False, na=False))
].copy()

# Diagnóstico: inspecionar rótulos reais antes de filtrar
if base_func.empty:
    print("ATENÇÃO: nenhuma linha do RREO Anexo 02 com 'DESPESAS EMPENHADAS ATÉ O BIMESTRE'.")
    print("Anexos com '02':", [a for a in rreo['anexo'].dropna().unique() if '02' in str(a)])
    print("Colunas disponíveis:", rreo['coluna'].dropna().unique()[:20])
    print("Contas (primeiras 30):", rreo['conta'].dropna().unique()[:30])

# Lista de funções (rótulos exatos do MDF / plano de contas)
funcoes = [
    'Educação', 'Saúde', 'Assistência Social', 'Segurança Pública',
    'Urbanismo', 'Saneamento', 'Gestão Ambiental', 'Transporte',
    'Cultura', 'Desporto e Lazer', 'Encargos Especiais', 'Administração',
    'Judiciária', 'Essencial à Justiça', 'Relações Exteriores',
    'Trabalho', 'Energia', 'Comunicações', 'Direitos da Cidadania',
    'Habitação', 'Ciência e Tecnologia', 'Agricultura', 'Indústria',
    'Comércio e Serviços', 'Previdência Social', 'Saúde (funcional)',
]

# Selecionar por função, tolerando prefixo numérico e capitalização
linhas = []
for f in funcoes:
    # Aceita "Educação" ou "12 - Educação" ou "12. Educação"
    padrao = rf'^\s*(\d+\s*[-\.]?\s*)?{re.escape(f)}\s*$'
    sel = base_func[
        base_func['conta'].astype(str).str.match(padrao, case=False, na=False)
    ]
    if not sel.empty:
        serie = sel.groupby('exercicio')['valor'].max()
        serie.name = f
        linhas.append(serie)

# Montar DataFrame e garantir alinhamento de anos
if not linhas:
    raise ValueError(
        "Nenhuma função encontrada. Verifique os rótulos de 'conta' impressos acima "
        "e ajuste a lista 'funcoes'."
    )

despesas_func = pd.concat(linhas, axis=1).fillna(0)

# Garantir que todos os anos apareçam (inclusive 2024 se ausente)
todos_anos = sorted(rreo['exercicio'].dropna().unique())
despesas_func = despesas_func.reindex(todos_anos, fill_value=0)

# Gráfico de 100% empilhado
fig, ax = plt.subplots(figsize=(14, 8))

# Normalizar para 100%
totais = despesas_func.sum(axis=1)
despesas_pct = despesas_func.div(totais.replace(0, np.nan), axis=0) * 100
despesas_pct = despesas_pct.fillna(0)

despesas_pct.plot(kind='bar', stacked=True, ax=ax, width=0.8)

ax.set_title('Distribuição percentual das Despesas por Função (RREO Anexo 02)')
ax.set_ylabel('Percentual (%)')
ax.set_xlabel('Ano')
ax.set_xticklabels([str(a) for a in despesas_pct.index], rotation=45)
ax.legend(title='Função', bbox_to_anchor=(1.02, 1), loc='upper left', fontsize=8)
ax.grid(True, axis='y', linestyle='--', alpha=0.6)

# Anotar total em R$ no topo de cada barra (transparência do valor absoluto)
for i, (ano, total) in enumerate(totais.items()):
    if total > 0:
        ax.annotate(
            f'Total: R${total/1e6:,.1f}M',
            (i, 100.5),
            ha='center', va='bottom', fontsize=8, fontweight='bold'
        )

plt.tight_layout()
plt.show()
```


    
![png](output_37_0.png)
    


### Investimentos Realizados

Seção 2.2.3 (Despesas): a despesa orçamentária segue MCASP; Investimentos é o grupo 4 da natureza da despesa. O Manual distingue despesa de capital (grupos 4, 5, 6) de despesa corrente (grupos 1, 2, 3).


```python
investimentos = rreo[
    (rreo['anexo'].astype(str).str.contains('Anexo 01', case=False, na=False)) &
    (rreo['coluna'].astype(str).str.contains(
        r'DESPESAS EMPENHADAS ATÉ O BIMESTRE', case=False, na=False)) &
    (rreo['periodo'] == 6) &
    (rreo['conta'].astype(str).str.fullmatch(
        r'INVESTIMENTOS', case=False, na=False))
].copy()

if investimentos.empty:
    print("ATENÇÃO: 'INVESTIMENTOS' não encontrado no Anexo 01.")
    print("Contas com 'INVEST':",
          [c for c in rreo['conta'].dropna().unique() if 'INVEST' in c.upper()][:20])

invest_agg = investimentos.groupby('exercicio')['valor'].max()  # max evita duplicação

# Garantir todos os anos
todos_anos = sorted(rreo['exercicio'].dropna().unique())
invest_agg = invest_agg.reindex(todos_anos, fill_value=0)

plt.figure(figsize=(10, 6))
plt.bar(invest_agg.index.astype(str), invest_agg.values/1e6, color='#009E73')
plt.title('Investimentos (grupo 4) — despesa empenhada (RREO Anexo 01)')
plt.ylabel('Valor (R$ milhões)')
plt.xlabel('Ano')
plt.grid(True, axis='y')
plt.tight_layout()
plt.show()
```


    
![png](output_39_0.png)
    


## Sustentabilidade Fiscal

### Indicadores de Endividamento

* Seção 2.2.6.2 (Análise da Dívida Consolidada): o Manual define DC e DCL como conceitos distintos; a RCL é a base de comparação.

* Seção 2.2.2.1.2 (Deduções da RCL): a RCL é apurada conforme MDF, não é a receita total.

* Resolução do Senado nº 40/2001: limite de 120% da RCL para DC. Usar RCL (não receita total) é obrigatório.


```python
# Base do Anexo 02 
base02 = rgf[
    rgf['anexo'].astype(str).str.contains('Anexo 02', case=False, na=False)
].copy()

# Função de extração robusta
def extrair_saldo_anexo02(regex_conta):
    """Extrai o saldo do exercício corrente de uma conta do RGF Anexo 02.
    Tenta: (a) coluna 'Saldo do exercício corrente'; (b) 'Até o 3º Quadrimestre';
    (c) qualquer coluna. Retorna Series indexada por exercicio."""
    filtros_coluna = [
        r'Saldo do exerc[ií]cio corrente|SALDO DO EXERC[IÍ]CIO CORRENTE',
        r'Até o 3º Quadrimestre',
        r'.*',  # qualquer coluna
    ]
    for regex_col in filtros_coluna:
        sel = base02[
            (base02['periodo'] == 3) &
            (base02['coluna'].astype(str).str.contains(regex_col, case=False, na=False)) &
            (base02['conta'].astype(str).str.contains(regex_conta, case=False, na=False))
        ]
        if not sel.empty:
            return sel.groupby('exercicio')['valor'].max()
    # Fallback final: sem filtro de período
    sel = base02[
        (base02['conta'].astype(str).str.contains(regex_conta, case=False, na=False))
    ]
    if sel.empty:
        print(f"  ATENÇÃO: nenhuma linha para '{regex_conta}'.")
        return pd.Series(dtype=float)
    return sel.groupby('exercicio')['valor'].max()

# Extrair DC e DCL (rótulos reais confirmados)
dc_bruta = extrair_saldo_anexo02(r'DÍVIDA CONSOLIDADA\s*-\s*DC\s*\(I\)')
dcl      = extrair_saldo_anexo02(r'DÍVIDA CONSOLIDADA LÍQUIDA\s*\(DCL\)')

# Fallback explícito para DC, caso o regex principal falhe
if dc_bruta.empty:
    print("Fallback: tentando 'DÍVIDA CONSOLIDADA' sem 'LÍQUIDA'...")
    dc_bruta = extrair_saldo_anexo02(r'DÍVIDA CONSOLIDADA(?!\s*LÍQUIDA)')

print("\nDC bruta extraída (R$):")
print(dc_bruta)
print("\nDCL extraída (R$):")
print(dcl)

# RCL (RGF Anexo 06)
rcl = rgf[
    (rgf['anexo'].astype(str).str.contains('Anexo 06', case=False, na=False)) &
    (rgf['periodo'] == 3) &
    (rgf['coluna'].astype(str).str.contains('VALOR|Valor', case=False, na=False)) &
    (rgf['conta'].astype(str).str.fullmatch(r'Receita Corrente Líquida', case=False, na=False))
].groupby('exercicio')['valor'].max()

print("\nRCL extraída (R$):")
print(rcl)

# Alinhar índices
anos = sorted(set(dc_bruta.index) | set(dcl.index) | set(rcl.index))
dc_bruta = dc_bruta.reindex(anos, fill_value=0)
dcl      = dcl.reindex(anos, fill_value=0)
rcl      = rcl.reindex(anos, fill_value=0)

# Indicadores (%)
dc_rcl  = (dc_bruta / rcl.replace(0, np.nan) * 100)
dcl_rcl = (dcl      / rcl.replace(0, np.nan) * 100)

print("\nDC/RCL (%):")
print(dc_rcl.round(2))
print("\nDCL/RCL (%):")
print(dcl_rcl.round(2))

# Gráfico
fig, ax = plt.subplots(figsize=(11, 6))

# Linhas de DC/RCL e DCL/RCL
ax.plot(dc_rcl.index.astype(str), dc_rcl.values,
        marker='o', linewidth=2.5, color='#D55E00',
        label='DC / RCL (%)')
ax.plot(dcl_rcl.index.astype(str), dcl_rcl.values,
        marker='s', linewidth=2.5, color='#0072B2',
        label='DCL / RCL (%)')

# Rótulos de valor sobre cada ponto (opcional, mas transparente)
for x, y in zip(dc_rcl.index.astype(str), dc_rcl.values):
    if pd.notna(y):
        ax.annotate(f'{y:.1f}%', (x, y), textcoords='offset points',
                    xytext=(0, 8), ha='center', fontsize=8, color='#D55E00')
for x, y in zip(dcl_rcl.index.astype(str), dcl_rcl.values):
    if pd.notna(y):
        ax.annotate(f'{y:.1f}%', (x, y), textcoords='offset points',
                    xytext=(0, -14), ha='center', fontsize=8, color='#0072B2')

# Limite legal (Resolução Senado 40/2001) — 120% da RCL para DC
ax.axhline(y=120, color='red', linestyle='--', linewidth=2,
           label='Limite Res. Senado 40/2001 (120% da RCL)')
ax.axhline(y=0, color='black', linewidth=0.8)

# Formatação
ax.set_title('Endividamento: DC e DCL sobre RCL (%)')
ax.set_ylabel('Percentual (%)')
ax.set_xlabel('Ano')
ax.set_ylim(bottom=min(0, float(np.nanmin([dc_rcl.min(), dcl_rcl.min()])) * 0.9),
            top=max(130, float(np.nanmax([dc_rcl.max(), dcl_rcl.max()])) * 1.1))
ax.legend(loc='upper right')
ax.grid(True, linestyle='--', alpha=0.6)

plt.tight_layout()
plt.show()
```

    
    DC bruta extraída (R$):
    exercicio
    2019   14,591,827.85
    2020   12,650,479.49
    2021    9,365,141.45
    2022    4,814,293.15
    2023   48,242,503.77
    2024   32,180,347.69
    2025   34,619,038.27
    Name: valor, dtype: float64
    
    DCL extraída (R$):
    exercicio
    2019     7,448,283.95
    2020     2,734,200.64
    2021   -14,410,762.57
    2022   -16,492,908.32
    2023    66,097,109.37
    2024    52,585,944.34
    2025     1,282,177.67
    Name: valor, dtype: float64
    
    RCL extraída (R$):
    exercicio
    2019   176,174,184.26
    2020   227,375,349.79
    2021   248,293,833.78
    2022   279,115,889.94
    2023   289,114,191.99
    2024   331,060,185.69
    2025   366,134,265.59
    Name: valor, dtype: float64
    
    DC/RCL (%):
    exercicio
    2019    8.28
    2020    5.56
    2021    3.77
    2022    1.72
    2023   16.69
    2024    9.72
    2025    9.46
    Name: valor, dtype: float64
    
    DCL/RCL (%):
    exercicio
    2019    4.23
    2020    1.20
    2021   -5.80
    2022   -5.91
    2023   22.86
    2024   15.88
    2025    0.35
    Name: valor, dtype: float64



    
![png](output_42_1.png)
    


### Capacidade de Financiamento

* Seção 2.2.2.1.4 (Receita Primária) e 2.2.3 (Despesas): o resultado primário é acima da linha, excluindo juros, encargos, amortizações e, a partir de 2024, o impacto do RPPS (MDF 14ª ed., p. 264).

* O Manual define Necessidade de Financiamento (seção 2.2.3) como déficit primário + amortização + juros.


```python
rec_financeiras = rreo[
    (rreo['anexo'].astype(str).str.contains('Anexo 01', case=False, na=False)) &
    (rreo['coluna'].astype(str).str.contains('Até o Bimestre', case=False, na=False)) &
    (rreo['periodo'] == 6) &
    (rreo['conta'].astype(str).str.fullmatch(
        r'OPERAÇÕES DE CRÉDITO|AMORTIZAÇÃO DE EMPRÉSTIMOS', case=False, na=False))
].groupby('exercicio')['valor'].max()

rec_primarias = rec_agg.sub(rec_financeiras.reindex(rec_agg.index, fill_value=0), fill_value=0)

# Despesas primárias (excluir juros, encargos e amortização)
desp_financeiras = rreo[
    (rreo['anexo'].astype(str).str.contains('Anexo 01', case=False, na=False)) &
    (rreo['coluna'].astype(str).str.contains('DESPESAS EMPENHADAS ATÉ O BIMESTRE',
                                             case=False, na=False)) &
    (rreo['periodo'] == 6) &
    (rreo['conta'].astype(str).str.contains(
        r'JUROS E ENCARGOS DA DÍVIDA|AMORTIZAÇÃO DA DÍVIDA', case=False, na=False))
].groupby('exercicio')['valor'].max()

desp_primarias = desp_agg.sub(desp_financeiras.reindex(desp_agg.index, fill_value=0), fill_value=0)

# Resultado primário (acima da linha)
resultado_primario = rec_primarias - desp_primarias

# Encargos da dívida (juros + amortização)
encargos_divida = desp_financeiras.reindex(resultado_primario.index, fill_value=0)

# Necessidade de financiamento
necessidade = -resultado_primario + encargos_divida

# Alinhar e plotar
anos = sorted(set(rec_primarias.index) | set(desp_primarias.index))
resultado_primario = resultado_primario.reindex(anos, fill_value=0)
necessidade = necessidade.reindex(anos, fill_value=0)

fig, ax = plt.subplots(figsize=(12, 6))
x = np.arange(len(anos))
width = 0.35
ax.bar(x - width/2, resultado_primario/1e6, width,
       label='Resultado Primário (acima da linha)',
       color=['#009E73' if v >= 0 else '#D55E00' for v in resultado_primario.values])
ax.bar(x + width/2, necessidade/1e6, width,
       label='Necessidade de Financiamento',
       color=['#D55E00' if v > 0 else '#E69F00' for v in necessidade.values])
ax.axhline(0, color='black', linewidth=0.8)
ax.set_xticks(x)
ax.set_xticklabels([str(a) for a in anos])
ax.set_title('Resultado Primário e Necessidade de Financiamento (R$ milhões)')
ax.set_ylabel('Valor (R$ milhões)')
ax.set_xlabel('Ano')
ax.legend()
ax.grid(True, axis='y', linestyle='--', alpha=0.6)
plt.tight_layout()
plt.show()
```


    
![png](output_44_0.png)
    



```python
variacao_dcl = dcl.diff().reindex(resultado_primario.index, fill_value=0)

fig, ax = plt.subplots(figsize=(12, 6))
x = np.arange(len(resultado_primario))
ax.bar(x - 0.2, resultado_primario/1e6, 0.4,
       label='Resultado Primário', color='#0072B2')
ax.bar(x + 0.2, variacao_dcl/1e6, 0.4,
       label='Variação da DCL', color='#E69F00')
ax.axhline(0, color='black', linewidth=0.8)
ax.set_xticks(x)
ax.set_xticklabels([str(a) for a in resultado_primario.index])
ax.set_title('Resultado Primário vs Variação da DCL (R$ milhões)')
ax.set_ylabel('Valor (R$ milhões)')
ax.set_xlabel('Ano')
ax.legend()
ax.grid(True, axis='y', linestyle='--', alpha=0.6)
plt.tight_layout()
plt.show()
```


    
![png](output_45_0.png)
    


### Relatório Consolidado

* Seção 2.2.1 (Objetivos gerais): a análise deve apurar metas, comparar entes e calcular capacidade de pagamento. O resumo deve refletir esses três eixos.

* Seção 2.2.6.2: DC e DCL são conceitos distintos; não se somam.

* Seção 2.2.2.1.2: a base é RCL, não receita total.


```python
anos_resumo = sorted(set(rec_agg.index) | set(desp_agg.index) |
                     set(resultado_primario.index) | set(dcl.index) |
                     set(rcl.index) | set(liquidez.index))

resumo = pd.DataFrame(index=anos_resumo)
resumo['Receita Total (R$ mi)'] = (rec_agg.reindex(anos_resumo, fill_value=0) / 1e6).round(2)
resumo['Despesa Total (R$ mi)'] = (desp_agg.reindex(anos_resumo, fill_value=0) / 1e6).round(2)
resumo['Resultado Primário (R$ mi)'] = (resultado_primario.reindex(anos_resumo, fill_value=0) / 1e6).round(2)
resumo['DC (R$ mi)'] = (dc_bruta.reindex(anos_resumo, fill_value=0) / 1e6).round(2)
resumo['DCL (R$ mi)'] = (dcl.reindex(anos_resumo, fill_value=0) / 1e6).round(2)
resumo['DTP/RCL (%)'] = (relacao.reindex(anos_resumo).round(2))
resumo['Liquidez Corrente'] = (liquidez.reindex(anos_resumo).round(2))
resumo['DC/RCL (%)'] = (dc_rcl.reindex(anos_resumo).round(2))
resumo['DCL/RCL (%)'] = (dcl_rcl.reindex(anos_resumo).round(2))

print("\nRESUMO FISCAL (Manual de Análise Fiscal 2026):")
display(resumo)

# Salvar CSV
resumo.to_csv('resumo_fiscal.csv', sep=';', encoding='utf-8-sig')
```

    
    RESUMO FISCAL (Manual de Análise Fiscal 2026):



<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>Receita Total (R$ mi)</th>
      <th>Despesa Total (R$ mi)</th>
      <th>Resultado Primário (R$ mi)</th>
      <th>DC (R$ mi)</th>
      <th>DCL (R$ mi)</th>
      <th>DTP/RCL (%)</th>
      <th>Liquidez Corrente</th>
      <th>DC/RCL (%)</th>
      <th>DCL/RCL (%)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>2019</th>
      <td>185.69</td>
      <td>212.08</td>
      <td>-9.19</td>
      <td>14.59</td>
      <td>7.45</td>
      <td>46.20</td>
      <td>2.51</td>
      <td>8.28</td>
      <td>4.23</td>
    </tr>
    <tr>
      <th>2020</th>
      <td>235.90</td>
      <td>213.63</td>
      <td>26.04</td>
      <td>12.65</td>
      <td>2.73</td>
      <td>41.43</td>
      <td>3.62</td>
      <td>5.56</td>
      <td>1.20</td>
    </tr>
    <tr>
      <th>2021</th>
      <td>254.99</td>
      <td>248.37</td>
      <td>9.56</td>
      <td>9.37</td>
      <td>-14.41</td>
      <td>40.32</td>
      <td>3.77</td>
      <td>3.77</td>
      <td>-5.80</td>
    </tr>
    <tr>
      <th>2022</th>
      <td>299.92</td>
      <td>290.54</td>
      <td>11.14</td>
      <td>4.81</td>
      <td>-16.49</td>
      <td>49.20</td>
      <td>13.17</td>
      <td>1.72</td>
      <td>-5.91</td>
    </tr>
    <tr>
      <th>2023</th>
      <td>310.90</td>
      <td>325.91</td>
      <td>-12.99</td>
      <td>48.24</td>
      <td>66.10</td>
      <td>46.32</td>
      <td>3.75</td>
      <td>16.69</td>
      <td>22.86</td>
    </tr>
    <tr>
      <th>2024</th>
      <td>351.67</td>
      <td>343.71</td>
      <td>15.68</td>
      <td>32.18</td>
      <td>52.59</td>
      <td>39.98</td>
      <td>4.16</td>
      <td>9.72</td>
      <td>15.88</td>
    </tr>
    <tr>
      <th>2025</th>
      <td>393.65</td>
      <td>359.57</td>
      <td>43.80</td>
      <td>34.62</td>
      <td>1.28</td>
      <td>35.33</td>
      <td>3.27</td>
      <td>9.46</td>
      <td>0.35</td>
    </tr>
  </tbody>
</table>
</div>


### Restos a pagar

* Seção 2.2.6.2: RAP é dedução da DCL; o Manual distingue processados (já liquidados) de não processados (empenhados). Somar os dois sem separar distorce a análise.

* Seção 2.1.1: a fonte é o Siconfi; usar contains('Anexo 02') e fullmatch nos rótulos evita misturar anexos.

* abs(): RAP é passivo; reportar em módulo é o correto para visualização de estoque.


```python
#  Base do Anexo 02
base02 = rgf[
    rgf['anexo'].astype(str).str.contains('Anexo 02', case=False, na=False)
].copy()

# Diagnóstico: inspecionar contas de RAP
print("Contas com 'Restos a Pagar' no Anexo 02:")
contas_rap = [c for c in base02['conta'].dropna().unique()
              if 'RESTO' in str(c).upper()]
print(contas_rap)
print("\nColunas disponíveis no Anexo 02:")
print(base02['coluna'].dropna().unique())

# Filtro tolerante: coluna de fechamento (3º Quadrimestre) ou saldo do exercício corrente ---
# Este ente usa 'Até o 3º Quadrimestre'; outros podem usar 'Saldo do exercício corrente'.
rap_estoque = base02[
    (base02['periodo'] == 3) &
    (base02['coluna'].astype(str).str.contains(
        r'Até o 3º Quadrimestre|Saldo do exerc[ií]cio corrente|SALDO DO EXERC[IÍ]CIO CORRENTE',
        case=False, na=False)) &
    (base02['conta'].astype(str).str.contains(r'Restos a Pagar', case=False, na=False))
].copy()

# Fallback: se vazio, tentar qualquer coluna de saldo do exercício
if rap_estoque.empty:
    print("\nFallback: tentando qualquer coluna do Anexo 02...")
    rap_estoque = base02[
        (base02['periodo'] == 3) &
        (base02['conta'].astype(str).str.contains(r'Restos a Pagar', case=False, na=False))
    ].copy()

if rap_estoque.empty:
    raise ValueError(
        "Nenhuma linha de 'Restos a Pagar' no RGF Anexo 02. "
        "Verifique as contas impressas acima."
    )

# Distinguir Processados vs Não Processados
# O rótulo pode ser '(-) Restos a Pagar Processados' ou 'Restos a Pagar Não Processados'.
def classificar_rap(conta):
    c = str(conta).lower()
    if 'não processados' in c or 'nao processados' in c:
        return 'Não Processados'
    if 'processados' in c:
        return 'Processados'
    return 'Restos a Pagar (total)'

rap_estoque['tipo'] = rap_estoque['conta'].apply(classificar_rap)

# Pivot + módulo (RAP é passivo)
rap_evolucao = (
    rap_estoque
    .pivot_table(index='exercicio', columns='tipo', values='valor', aggfunc='max')
    .fillna(0)
    .abs()
)

# Alinhar anos
todos_anos = sorted(rgf['exercicio'].dropna().unique())
rap_evolucao = rap_evolucao.reindex(todos_anos, fill_value=0)

# Verificação final
if rap_evolucao.empty or rap_evolucao.select_dtypes(include='number').shape[1] == 0:
    raise ValueError("rap_evolucao sem dados numéricos. Inspecione 'rap_estoque' acima.")

print("\nRAP agregado (R$):")
print(rap_evolucao)

# Formatter
def format_brl(x, pos=None):
    if abs(x) >= 1e6:
        return f'R${x/1e6:,.1f}M'
    elif abs(x) >= 1e3:
        return f'R${x/1e3:,.0f}K'
    return f'R${x:,.0f}'

formatter_fino = FuncFormatter(format_brl)

# Gráfico
fig, ax = plt.subplots(figsize=(14, 7))
rap_evolucao.plot(kind='bar', stacked=True, ax=ax, width=0.75)

# Rotular segmentos
for container in ax.containers:
    for rect in container:
        h = rect.get_height()
        if h > 0:
            ax.annotate(
                format_brl(h),
                (rect.get_x() + rect.get_width()/2, rect.get_y() + h/2),
                ha='center', va='center',
                fontsize=8, color='white', fontweight='bold'
            )

# Rotular total no topo
totais = rap_evolucao.sum(axis=1)
for i, (ano, total) in enumerate(totais.items()):
    if total > 0:
        ax.annotate(
            f'Total: {format_brl(total)}',
            (i, total),
            ha='center', va='bottom',
            fontsize=9, fontweight='bold', color='black'
        )

ax.set_title('Restos a Pagar — estoque no RGF Anexo 02 (R$)')
ax.set_ylabel('Valor (R$)')
ax.set_xlabel('Ano')
ax.yaxis.set_major_formatter(formatter_fino)
ax.set_xticklabels([str(a) for a in rap_evolucao.index], rotation=45)
ax.legend(title='Tipo', bbox_to_anchor=(1.02, 1), loc='upper left')
ax.grid(True, axis='y', linestyle='--', alpha=0.6)
plt.tight_layout()
plt.show()
```

    Contas com 'Restos a Pagar' no Anexo 02:
    ['(-) Restos a Pagar Processados']
    
    Colunas disponíveis no Anexo 02:
    <StringArray>
    ['SALDO DO EXERCÍCIO ANTERIOR',       'Até o 1º Quadrimestre',
           'Até o 2º Quadrimestre',       'Até o 3º Quadrimestre']
    Length: 4, dtype: str
    
    RAP agregado (R$):
    tipo        Processados
    exercicio              
    2019       2,487,120.41
    2020         789,527.73
    2021       2,391,407.83
    2022       4,823,397.79
    2023      21,966,618.44
    2024      26,475,920.23
    2025      14,358,072.88



    
![png](output_49_1.png)
    


**Fontes:**

https://siconfi.tesouro.gov.br/siconfi/pages/public/conteudo/conteudo.jsf?id=55303
https://www.tesourotransparente.gov.br/temas/contabilidade-e-custos/relatorios-contabeis-e-fiscais-de-estados-df-e-municipios
https://github.com/tchiluanda/rsiconfi
https://gist.github.com/fernandobarbalho/61778bc58ad44735f116de94973c165b
https://siconfi.tesouro.gov.br/siconfi/pages/public/arquivo/conteudo/Cartilha_do_Finbra_2023.pdf
https://www.tesourotransparente.gov.br/publicacoes/manual-de-analise-fiscal-de-estados-e-municipios/2026/114?ano_selecionado=2026


```python

```
