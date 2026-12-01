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
from matplotlib.lines import Line2D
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
      <td>6452576.94</td>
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
      <td>6637470.25</td>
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
      <td>6602453.67</td>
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
      <td>6214865.73</td>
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
      <td>6263311.15</td>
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
      <td>25422898.59</td>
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
      <td>8261758.77</td>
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
      <td>40383276.05</td>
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
      <td>2.230030e+08</td>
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
      <td>2.230030e+08</td>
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
      <td>2.334477e+07</td>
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
      <td>1.047000e+01</td>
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
      <td>2.334477e+07</td>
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
      <td>5.354000e+01</td>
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
      <td>-5.354000e+01</td>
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
      <td>4.980483e+07</td>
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
      <td>1.500000e+01</td>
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
      <td>2.234000e+01</td>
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
      <td>2.033121e+08</td>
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
      <td>1.342984e+08</td>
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
      <td>9.677066e+06</td>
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
      <td>9.677066e+06</td>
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
      <td>9.677066e+06</td>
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
      <td>1.978996e+06</td>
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
      <td>1.978996e+06</td>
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
      <td>3.854012e+06</td>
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
      <td>3.854012e+06</td>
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
      <td>1.199437e+08</td>
      <td>75313</td>
    </tr>
  </tbody>
</table>
<p>10928 rows × 11 columns</p>
</div>




```python
dca.to_csv('dca.csv', sep=';', index=False, encoding='utf-8-sig')
```

### Primeiro, estruturamos a análise


```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from matplotlib.ticker import FuncFormatter
import ipywidgets as widgets
from IPython.display import display

# Configurações de estilo - CORREÇÃO AQUI
#sns.set_theme(style="whitegrid")  # Alternativa moderna
# plt.style.use('seaborn-v0_8')  # Alternativa se preferir

def millions(x, pos):
    """Formatador para valores em milhões"""
    return 'R$%1.0fM' % (x * 1e-6)

formatter = FuncFormatter(millions)

sns.set_palette("husl")
pd.options.display.float_format = '{:,.2f}'.format
plt.rcParams['figure.figsize'] = (12, 6)

# Carregar os dados (substitua pelos seus arquivos reais)
rgf = pd.read_csv('rgf.csv', sep=';')
#rgf = rgf[~rgf['conta'].str.contains('TOTAL|SALDO', regex=True, na=False)]
rreo = pd.read_csv('rreo.csv', sep=';')
dca = pd.read_csv('dca.csv', sep=';')
```

## Análise Temporal

### Evolução do Balanço Patrimonial


```python
# Configurações iniciais
#plt.style.use('seaborn-v0_8')
#plt.rcParams['figure.figsize'] = (12, 7)

# 1. Filtrar e preparar os dados
balanco = dca[dca['conta'].str.contains('Ativo|Passivo|Patrimônio', case=False, regex=True)]
balanco_pivot = balanco.pivot_table(index='exercicio', columns='conta', values='valor', aggfunc='sum')

# 2. Definir contas padrão para seleção automática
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

# 2. Criar widgets interativos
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

# 3. Função para atualizar o gráfico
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

# 4. Criar saída interativa
out = widgets.interactive_output(update_plot, {
    'contas': contas_selecionadas,
    'visualizacao': tipo_visualizacao
})

# 5. Organizar e exibir a interface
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


```python
# Extrair receitas e despesas totais do RREO
receitas = rreo[(rreo['anexo'].str.contains('Anexo 01')) & 
                 (rreo['coluna'].str.contains('Até o Bimestre')) &
                 (rreo['periodo'] == 6) &
                 ((rreo['conta'].str.contains(r'RECEITAS \(EXCETO INTRA-ORÇAMENTÁRIAS\)', case=True)))]

despesas = rreo[(rreo['anexo'].str.contains('Anexo 01')) & 
                 (rreo['coluna'].str.contains('DESPESAS PAGAS ATÉ O BIMESTRE')) &
                 (rreo['periodo'] == 6) &
                 ((rreo['conta'].str.contains(r'DESPESAS \(EXCETO INTRA-ORÇAMENTÁRIAS\)', case=True)))]
    

# Agregar por ano
rec_agg = receitas.groupby('exercicio')['valor'].sum()
desp_agg = despesas.groupby('exercicio')['valor'].sum()

# Gráfico comparativo
plt.figure(figsize=(12, 6))
plt.plot(rec_agg.index, rec_agg, label='Receitas Totais', marker='o')
plt.plot(desp_agg.index, desp_agg, label='Despesas Totais', marker='o')
plt.fill_between(rec_agg.index, rec_agg, desp_agg, where=(rec_agg > desp_agg), 
                 interpolate=True, alpha=0.25, label='Superávit')
plt.fill_between(rec_agg.index, rec_agg, desp_agg, where=(rec_agg <= desp_agg), 
                 interpolate=True, alpha=0.25, color='red', label='Déficit')


plt.title('Evolução de Receitas vs Despesas (2019-2024)')
plt.ylabel('Valor (R$ milhões)')
plt.xlabel('Ano')
plt.gca().yaxis.set_major_formatter(formatter)
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.show()
```


    
![png](output_17_0.png)
    



```python
desp_agg
```




    exercicio
    2019   183,946,248.45
    2020   205,106,507.16
    2021   223,460,864.25
    2022   258,613,886.61
    2023   299,159,606.50
    2024   320,628,805.07
    2025   342,340,887.83
    Name: valor, dtype: float64



### Trajetória da Dívida Pública


```python
# Extrair dívida do RGF (Anexo 06)
# Extrair dívida do RGF (Anexo 02)
divida = rgf[(rgf['anexo'].str.contains('Anexo 02')) & 
             (rgf['coluna'].str.contains('Até o 3º')) &
             ((rgf['conta'].str.contains('De Contribuições Previdenciárias', case=True)) |
              (rgf['conta'].str.contains('De Demais Contribuições', case=True)) |
              (rgf['conta'].str.contains('Empréstimos', case=True)))]

divida_agg = divida.pivot_table(index='exercicio', columns='conta', values='valor', aggfunc='sum')

plt.figure(figsize=(12, 6))
divida_agg.plot(kind='bar', stacked=True, ax=plt.gca())
plt.title('Trejetória da Dívida Pública (2019-2024)')
plt.ylabel('Valor (R$)')
plt.xlabel('Ano')
plt.gca().yaxis.set_major_formatter(formatter)
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```


    
![png](output_20_0.png)
    


### Valores não integrantes da Dívida Consolidada


```python
# Extrair dívida do RGF (Anexo 06)
# Extrair dívida do RGF (Anexo 02)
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


```python
# Extrair dívida do RGF (Anexo 02)
divida = rgf[(rgf['anexo'].str.contains('Anexo 02')) & 
             (rgf['coluna'].str.contains('Até o 3º')) &
             (rgf['periodo'] == 3) &
             ((rgf['conta'].str.contains('Precatórios', case=True)))].copy()

# --- ALTERAÇÃO CRUCIAL AQUI --- 
# Aplicar a inversão SOMENTE nos valores negativos
def ajustar_sinal(valor):
    """Multiplica por -1 apenas se o valor for negativo"""
    return valor * -1 if valor < 0 else valor

# Aplicar a função à coluna de valor
divida['valor_nominal'] = divida['valor'].apply(ajustar_sinal)
# --- FIM DA ALTERAÇÃO ---

# Usar a nova coluna 'valor_nominal' na pivot_table
divida_agg = divida.pivot_table(index='exercicio', columns='conta', values='valor_nominal', aggfunc='sum')

plt.figure(figsize=(12, 6))
divida_agg.plot(kind='bar', stacked=True, ax=plt.gca())
plt.title('Precatórios (2019-2024) - valores nominais')
plt.ylabel('Valor (R$)')
plt.xlabel('Ano')
plt.gca().yaxis.set_major_formatter(formatter)
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```


    
![png](output_24_0.png)
    


### Restos a Pagar Processados


```python
# Extrair dívida do RGF (Anexo 06)
# Extrair dívida do RGF (Anexo 02)
rap = rgf[(rgf['anexo'].str.contains('Anexo 02')) & 
             (rgf['coluna'].str.contains('Até o 3º')) &
             (rgf['periodo'] == 3) &
             ((rgf['conta'].str.contains('Restos a Pagar Processados', case=True)))]

rap_agg = rap.pivot_table(index='exercicio', columns='conta', values='valor', aggfunc='sum')

plt.figure(figsize=(12, 6))
rap_agg.plot(kind='bar', stacked=True, ax=plt.gca())
plt.title('Restos a Pagar Processados (2019-2024)')
plt.ylabel('Valor (R$)')
plt.xlabel('Ano')
plt.gca().yaxis.set_major_formatter(formatter)
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```


    
![png](output_26_0.png)
    


## Indicadores Fiscais

### Despesa de Pessoal vs Receita Corrente Líquida


```python
# Extrair dados do RGF
pessoal = rgf[(rgf['anexo'].str.contains('Anexo 06')) & 
            (rgf['coluna'].str.contains('VALOR')) &
            (rgf['periodo'] == 3) &
            ((rgf['conta'].str.fullmatch('Despesa Total com Pessoal - DTP', case=True)))]

rcl = rgf[(rgf['anexo'].str.contains('Anexo 06')) & 
            (rgf['coluna'].str.contains('VALOR ATÉ O QUADRIMESTRE', case=False)) &
            (rgf['periodo'] == 3) &
            ((rgf['conta'].str.fullmatch('Receita Corrente Líquida', case=True)))]

# Calcular relação
relacao = pessoal.groupby('exercicio')['valor'].sum() / rcl.groupby('exercicio')['valor'].sum() * 100

# Gráfico com limite da LRF
plt.figure(figsize=(10, 6))
bars = plt.bar(relacao.index, relacao.values)
plt.axhline(y=54, color='red', linestyle='--', label='Limite LRF (54%)')

# Colorir barras acima do limite
for bar in bars:
    if bar.get_height() > 54:
        bar.set_color('red')

plt.title('Despesa de Pessoal / Receita Corrente Líquida (%)')
plt.ylabel('Percentual')
plt.xlabel('Ano')
plt.legend()
plt.grid(True, axis='y')
plt.tight_layout()
plt.show()
```


    
![png](output_29_0.png)
    



```python
# Extrair dados do RGF
pessoal = rgf[(rgf['anexo'].str.contains('Anexo 06')) & 
            (rgf['coluna'].str.contains('VALOR')) &
            (rgf['periodo'] == 3) &
            ((rgf['conta'].str.fullmatch('Despesa Total com Pessoal - DTP', case=True)))]

rcl = rgf[(rgf['anexo'].str.contains('Anexo 06')) & 
            (rgf['coluna'].str.contains('VALOR ATÉ O QUADRIMESTRE', case=False)) &
            (rgf['periodo'] == 3) &
            ((rgf['conta'].str.fullmatch('Receita Corrente Líquida', case=True)))]

# Agrupar por ano
pessoal_agg = pessoal.groupby('exercicio')['valor'].sum()
rcl_agg = rcl.groupby('exercicio')['valor'].sum()

# Criar DataFrame para plotagem - barra completa representa a RCL
df = pd.DataFrame({
    'Despesa com Pessoal': pessoal_agg,
    'RCL': rcl_agg - pessoal_agg
})

# Gráfico empilhado com formatação completa
fig, ax = plt.subplots(figsize=(14, 8))

# Plotar barras empilhadas - altura total = RCL
bars = df.plot(kind='bar', stacked=True, color=['#0072B2', '#E69F00'], ax=ax)
plt.title('Receita Corrente Líquida vs Despesa Total com Pessoal')
plt.ylabel('Valor (R$)')
plt.xlabel('Ano')
plt.gca().yaxis.set_major_formatter(formatter)
plt.xticks(rotation=45)

# Adicionar valores formatados em cada segmento das barras
for i, (idx, row) in enumerate(df.iterrows()):
    # Valor da despesa com pessoal
    if row['Despesa com Pessoal'] > 0:
        ax.text(i, row['Despesa com Pessoal'] / 2, 
                f'{row["Despesa com Pessoal"]:,.0f}',
                ha='center', va='center', fontsize=9, fontweight='bold',
                color='white')
    
    # Valor da RCL (acima da despesa)
    if row['RCL'] > 0:
        ax.text(i, row['Despesa com Pessoal'] + row['RCL'] / 2,
                f'{row["RCL"]:,.0f}',
                ha='center', va='center', fontsize=9, fontweight='bold',
                color='white')

# Adicionar linha tracejada do limite de 54% para cada ano
for i, (ano, valor_rcl) in enumerate(rcl_agg.items()):
    limite_54 = valor_rcl * 0.54
    ax.axhline(y=limite_54, xmin=(i + 0.8)/len(rcl_agg), xmax=(i + 0.2)/len(rcl_agg), 
               color='red', linestyle='--', linewidth=2, alpha=0.8)

# Adicionar legenda para as barras (vermelho e verde) no canto superior esquerdo
legend_elements_barras = [
    plt.Rectangle((0,0),1,1, facecolor='#0072B2', edgecolor='#0072B2', label='Despesa com Pessoal'),
    plt.Rectangle((0,0),1,1, facecolor='#E69F00', edgecolor='#E69F00', label='Receita Corrente Líquida')
]

# Adicionar legenda para a linha de limite (tracejada vermelha)
legend_elements_limite = [
    Line2D([0], [0], color='red', linestyle='--', linewidth=2, label='Limite Fiscal (54% da RCL)')
]

# Criar duas legendas separadas
primeira_legenda = ax.legend(handles=legend_elements_barras, loc='upper left', fontsize=11)
ax.add_artist(primeira_legenda)  # Manter a primeira legenda no gráfico
ax.legend(handles=legend_elements_limite, loc='upper center', fontsize=10)

plt.tight_layout()
plt.show()
```


    
![png](output_30_0.png)
    


### Liquidez e Capacidade de Pagamento


```python
# Extrair ativo e passivo circulante do DCA
ativo_circ = dca[dca['conta'].str.contains('Ativo Circulante', case=False)]
passivo_circ = dca[dca['conta'].str.contains('Passivo Circulante', case=False)]

# Calcular liquidez
liquidez = ativo_circ.groupby('exercicio')['valor'].sum() / passivo_circ.groupby('exercicio')['valor'].sum()

plt.figure(figsize=(10, 6))
plt.plot(liquidez.index, liquidez.values, marker='o')
plt.axhline(y=1, color='red', linestyle='--', label='Limite de Solvência')
plt.title('Índice de Liquidez Corrente (2019-2025)')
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


```python
# Aplicar o filtro primeiro
receitas_cat = rreo[(rreo['anexo'].str.contains('Anexo 01')) &
                    (rreo['coluna'].str.contains('Até o Bimestre')) &
                    (rreo['periodo'] == 6) &
                    ((rreo['conta'].str.contains('Receita|Multa|Indeniza|Imposto|Taxa|Aliena|Opera| \
                                                  Valor|Serviço|Tribut|Contrib|Transfer|Patrimon', 
                                                 case=True, 
                                                 regex=True)))].copy()


# Definir categorias macro para as receitas
def categorizar_macro_receita(conta):
    conta = str(conta).lower()
    if any(palavra in conta for palavra in ['tribut', 'imposto', 'iss', 'iptu', 'itbi']):
        return 'Receitas Tributárias'
    elif any(palavra in conta for palavra in ['contribuição', 'melhoria', 'taxa']):
        return 'Contribuições e Taxas'
    elif any(palavra in conta for palavra in ['transferência', 'convênio', 'fpm', 'fpe', 'royalties']):
        return 'Transferências'
    elif any(palavra in conta for palavra in ['patrimônio', 'aluguel', 'dividendo', 'renda']):
        return 'Receitas Patrimoniais'
    elif any(palavra in conta for palavra in ['serviço', 'tarifa', 'venda']):
        return 'Receitas de Serviços'
    else:
        return 'Outras Receitas'

# Aplicar a categorização
receitas_cat['macro_categoria'] = receitas_cat['conta'].apply(categorizar_macro_receita)

# Agrupar por macro categoria
receitas_macro = receitas_cat.groupby(['exercicio', 'macro_categoria'])['valor'].sum().unstack()

# Plotar com as categorias macro
plt.figure(figsize=(12, 6))
receitas_macro.plot(kind='bar', stacked=True, ax=plt.gca())
plt.title('Composição das Receitas por Fonte (2019-2025)')
plt.ylabel('Valor (R$)')
plt.xlabel('Ano')
plt.gca().yaxis.set_major_formatter(formatter)
plt.xticks(rotation=45)
plt.legend(title='Categorias de Receita', bbox_to_anchor=(1.05, 1), loc='upper left')
plt.tight_layout()
plt.show()
```


    
![png](output_35_0.png)
    


### Distribuição das Despesas por Função


```python
# Extrair despesas por função
despesas_func = rreo[rreo['anexo'].str.contains('Anexo 02') & 
                 rreo['conta'].str.contains('Educação|Saúde|Assistência|Segurança|Urbanismo', case=False)]

despesas_agg = despesas_func.groupby(['exercicio', 'conta'])['valor'].sum().unstack()

# Gráfico de 100% empilhado
(despesas_agg.div(despesas_agg.sum(axis=1), axis=0)*100).plot(
    kind='bar', stacked=True, figsize=(12, 6))
plt.title('Distribuição percentual das Despesas por função (2019-2025)')
plt.ylabel('Percentual (%)')
plt.xlabel('Ano')
plt.legend(title='Função', bbox_to_anchor=(1.05, 1))
plt.xticks(rotation=45)
plt.tight_layout()
plt.show()
```


    
![png](output_37_0.png)
    


### Investimentos Realizados


```python
# Extrair investimentos
investimentos = rreo[rreo['conta'].str.contains('Invest|Obras|Equip', case=False)]

invest_agg = investimentos.groupby('exercicio')['valor'].sum()

plt.figure(figsize=(10, 6))
plt.bar(invest_agg.index, invest_agg.values/1e6)
plt.title('Investimentos realizados (2019-2025)')
plt.ylabel('Valor (R$ milhões)')
plt.xlabel('Ano')
plt.grid(True, axis='y')
plt.tight_layout()
plt.show()
```


    
![png](output_39_0.png)
    


## Sustentabilidade Fiscal

### Indicadores de Endividamento


```python
# Calcular relação Dívida/Receita
divida_total = divida_agg.sum(axis=1)
receita_total = rec_agg
relacao_divida = divida_total / receita_total * 100

plt.figure(figsize=(10, 6))
plt.plot(relacao_divida.index, relacao_divida.values, marker='o')
plt.axhline(y=120, color='red', linestyle='--', label='Limite Recomendado (120%)')
plt.title('Relação Dívida Pública / Receita Total (%)')
plt.ylabel('Percentual')
plt.xlabel('Ano')
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.show()
```


    
![png](output_42_0.png)
    


### Capacidade de Financiamento


```python
# 1. Calcular o resultado primário
resultado_primario = rec_agg - desp_agg

# 2. Alternativas para estimar encargos da dívida:
# Opção 1: Usar 'Parcelamento e Renegociação de Dívidas' como proxy
encargos_divida = rgf[rgf['conta'].str.contains('Parcelamento e Renegociação de Dívidas', case=False)]\
                  .groupby('exercicio')['valor'].sum()

# Opção 2: Se vazio, usar variação da dívida consolidada líquida
if encargos_divida.empty:
    divida_liquida = rgf[rgf['conta'].str.contains('DÍVIDA CONSOLIDADA LÍQUIDA', case=False)]\
                    .groupby('exercicio')['valor'].sum()
    encargos_divida = divida_liquida.diff().fillna(0)  # Variação anual da dívida

# 3. Calcular necessidade de financiamento
necessidade = (desp_agg - rec_agg) + encargos_divida.reindex(rec_agg.index, fill_value=0)

# 4. Gráfico com tratamento para dados ausentes
plt.figure(figsize=(12, 6))

# Converter para milhões e tratar valores negativos
valores_plot = necessidade/1e6
cores = np.where(valores_plot > 0, 'red', 'green')

plt.bar(necessidade.index.astype(str), valores_plot, color=cores)
plt.title('Necessidade de Financiamento (2019-2025)\n(Considerando Parcelamento/Renegociação como Proxy para Juros)')
plt.ylabel('Valor (R$ milhões)')
plt.xlabel('Ano')

# Linha de equilíbrio
plt.axhline(0, color='black', linewidth=0.8)

plt.grid(True, axis='y')
plt.tight_layout()
plt.show()

# Exibir tabela com os componentes
print("\nTabela de Componentes (R$ mil):")
pd.DataFrame({
    'Receitas': rec_agg/1e6,
    'Despesas': desp_agg/1e6,
    'Resultado Primário': (rec_agg - desp_agg)/1e6,
    'Encargos da Dívida (Proxy)': encargos_divida.reindex(rec_agg.index, fill_value=0)/1e6,
    'Necessidade de Financiamento': necessidade/1e6
}).style.format('{:,.2f}')
```


    
![png](output_44_0.png)
    


    
    Tabela de Componentes (R$ mil):





<style type="text/css">
</style>
<table id="T_a47a2">
  <thead>
    <tr>
      <th class="blank level0" >&nbsp;</th>
      <th id="T_a47a2_level0_col0" class="col_heading level0 col0" >Receitas</th>
      <th id="T_a47a2_level0_col1" class="col_heading level0 col1" >Despesas</th>
      <th id="T_a47a2_level0_col2" class="col_heading level0 col2" >Resultado Primário</th>
      <th id="T_a47a2_level0_col3" class="col_heading level0 col3" >Encargos da Dívida (Proxy)</th>
      <th id="T_a47a2_level0_col4" class="col_heading level0 col4" >Necessidade de Financiamento</th>
    </tr>
    <tr>
      <th class="index_name level0" >exercicio</th>
      <th class="blank col0" >&nbsp;</th>
      <th class="blank col1" >&nbsp;</th>
      <th class="blank col2" >&nbsp;</th>
      <th class="blank col3" >&nbsp;</th>
      <th class="blank col4" >&nbsp;</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th id="T_a47a2_level0_row0" class="row_heading level0 row0" >2019</th>
      <td id="T_a47a2_row0_col0" class="data row0 col0" >185.69</td>
      <td id="T_a47a2_row0_col1" class="data row0 col1" >183.95</td>
      <td id="T_a47a2_row0_col2" class="data row0 col2" >1.74</td>
      <td id="T_a47a2_row0_col3" class="data row0 col3" >151.29</td>
      <td id="T_a47a2_row0_col4" class="data row0 col4" >149.55</td>
    </tr>
    <tr>
      <th id="T_a47a2_level0_row1" class="row_heading level0 row1" >2020</th>
      <td id="T_a47a2_row1_col0" class="data row1 col0" >235.90</td>
      <td id="T_a47a2_row1_col1" class="data row1 col1" >205.11</td>
      <td id="T_a47a2_row1_col2" class="data row1 col2" >30.79</td>
      <td id="T_a47a2_row1_col3" class="data row1 col3" >48.95</td>
      <td id="T_a47a2_row1_col4" class="data row1 col4" >18.16</td>
    </tr>
    <tr>
      <th id="T_a47a2_level0_row2" class="row_heading level0 row2" >2021</th>
      <td id="T_a47a2_row2_col0" class="data row2 col0" >254.99</td>
      <td id="T_a47a2_row2_col1" class="data row2 col1" >223.46</td>
      <td id="T_a47a2_row2_col2" class="data row2 col2" >31.53</td>
      <td id="T_a47a2_row2_col3" class="data row2 col3" >23.35</td>
      <td id="T_a47a2_row2_col4" class="data row2 col4" >-8.17</td>
    </tr>
    <tr>
      <th id="T_a47a2_level0_row3" class="row_heading level0 row3" >2022</th>
      <td id="T_a47a2_row3_col0" class="data row3 col0" >299.92</td>
      <td id="T_a47a2_row3_col1" class="data row3 col1" >258.61</td>
      <td id="T_a47a2_row3_col2" class="data row3 col2" >41.30</td>
      <td id="T_a47a2_row3_col3" class="data row3 col3" >17.25</td>
      <td id="T_a47a2_row3_col4" class="data row3 col4" >-24.05</td>
    </tr>
    <tr>
      <th id="T_a47a2_level0_row4" class="row_heading level0 row4" >2023</th>
      <td id="T_a47a2_row4_col0" class="data row4 col0" >310.90</td>
      <td id="T_a47a2_row4_col1" class="data row4 col1" >299.16</td>
      <td id="T_a47a2_row4_col2" class="data row4 col2" >11.74</td>
      <td id="T_a47a2_row4_col3" class="data row4 col3" >61.51</td>
      <td id="T_a47a2_row4_col4" class="data row4 col4" >49.76</td>
    </tr>
    <tr>
      <th id="T_a47a2_level0_row5" class="row_heading level0 row5" >2024</th>
      <td id="T_a47a2_row5_col0" class="data row5 col0" >351.67</td>
      <td id="T_a47a2_row5_col1" class="data row5 col1" >320.63</td>
      <td id="T_a47a2_row5_col2" class="data row5 col2" >31.04</td>
      <td id="T_a47a2_row5_col3" class="data row5 col3" >256.87</td>
      <td id="T_a47a2_row5_col4" class="data row5 col4" >225.83</td>
    </tr>
    <tr>
      <th id="T_a47a2_level0_row6" class="row_heading level0 row6" >2025</th>
      <td id="T_a47a2_row6_col0" class="data row6 col0" >393.65</td>
      <td id="T_a47a2_row6_col1" class="data row6 col1" >342.34</td>
      <td id="T_a47a2_row6_col2" class="data row6 col2" >51.31</td>
      <td id="T_a47a2_row6_col3" class="data row6 col3" >257.17</td>
      <td id="T_a47a2_row6_col4" class="data row6 col4" >205.86</td>
    </tr>
  </tbody>
</table>





```python
# Versão alternativa usando múltiplos componentes da dívida
componentes_divida = [
    'Parcelamento e Renegociação de Dívidas',
    'Empréstimos',
    'Financiamentos',
    'Dívida Contratual'
]

encargos_completos = rgf[rgf['conta'].str.contains('|'.join(componentes_divida), case=False)]\
                     .groupby('exercicio')['valor'].sum()

# Se ainda vazio, usar variação da dívida consolidada bruta
if encargos_completos.empty:
    divida_bruta = rgf[rgf['conta'].str.contains('DÍVIDA CONSOLIDADA', case=False)]\
                  .groupby('exercicio')['valor'].sum()
    encargos_completos = divida_bruta.diff().fillna(0)

# Calcular com os melhores dados disponíveis
necessidade_melhorada = (desp_agg - rec_agg) + encargos_completos.reindex(rec_agg.index, fill_value=0)

# Gráfico comparativo
fig, ax = plt.subplots(figsize=(12, 6))
width = 0.35
x = np.arange(len(necessidade.index))

ax.bar(x - width/2, (desp_agg - rec_agg)/1e6, width, label='Resultado Primário')
ax.bar(x + width/2, necessidade_melhorada/1e6, width, label='+ Encargos da Dívida (Proxy)')

ax.set_title('Análise da Necessidade de Financiamento (2019-2025)')
ax.set_ylabel('Valor (R$ mil)')
ax.set_xlabel('Ano')
ax.set_xticks(x)
ax.set_xticklabels(necessidade.index.astype(str))
ax.axhline(0, color='black', linewidth=0.8)
ax.legend()
ax.grid(True, axis='y')

plt.tight_layout()
plt.show()
```


    
![png](output_45_0.png)
    


### Relatório Consolidado


```python
# Criar tabela resumo com principais indicadores
resumo = pd.DataFrame({
    'Receita Total (R$)': rec_agg,
    'Despesa Total (R$)': desp_agg,
    'Resultado Primário (R$)': rec_agg - desp_agg,
    'Dívida Total (R$)': divida_total,
    'Despesa Pessoal/RCL (%)': relacao,
    'Liquidez Corrente': liquidez,
    'Dívida/Receita (%)': relacao_divida
})

print("\nRESUMO FISCAL (2019-2025):")
print(resumo.to_markdown(floatfmt=",.2f"))

# Salvar gráficos em arquivos
plt.savefig('analise_fiscal.png', dpi=300, bbox_inches='tight')
```

    
    RESUMO FISCAL (2019-2025):
    |   exercicio |   Receita Total (R$) |   Despesa Total (R$) |   Resultado Primário (R$) |   Dívida Total (R$) |   Despesa Pessoal/RCL (%) |   Liquidez Corrente |   Dívida/Receita (%) |
    |------------:|---------------------:|---------------------:|--------------------------:|--------------------:|--------------------------:|--------------------:|---------------------:|
    |        2019 |       185,690,805.34 |       183,946,248.45 |              1,744,556.89 |          448,434.88 |                     46.20 |                1.40 |                 0.24 |
    |        2020 |       235,898,556.05 |       205,106,507.16 |             30,792,048.89 |        1,135,995.08 |                     41.43 |                2.77 |                 0.48 |
    |        2021 |       254,986,264.78 |       223,460,864.25 |             31,525,400.53 |          415,980.10 |                     40.32 |                2.92 |                 0.16 |
    |        2022 |       299,916,009.48 |       258,613,886.61 |             41,302,122.87 |        2,177,141.05 |                     49.20 |                9.70 |                 0.73 |
    |        2023 |       310,903,033.74 |       299,159,606.50 |             11,743,427.24 |          865,600.92 |                     46.32 |                3.75 |                 0.28 |
    |        2024 |       351,665,957.65 |       320,628,805.07 |             31,037,152.58 |              nan    |                     39.98 |                4.42 |               nan    |
    |        2025 |       393,653,068.13 |       342,340,887.83 |             51,312,180.30 |        8,361,965.25 |                     35.33 |                3.27 |                 2.12 |



    <Figure size 1200x600 with 0 Axes>


### Restos a pagar


```python
# 1. Filtrar Restos a Pagar no RGF
restos_pagar = rgf[rgf['conta'].str.contains('RESTO[S]? A PAGAR', case=False, regex=True)]

# 2. Agrupar por ano e tipo (se houver categorias)
if not restos_pagar.empty:
    # Verificar se temos categorias de Restos a Pagar
    categorias_rp = restos_pagar['conta'].unique()
    print("Categorias encontradas de Restos a Pagar:", categorias_rp)
    
    # Agregar valores
    rp_evolucao = restos_pagar.groupby(['exercicio', 'conta'])['valor'].sum().unstack()
    
    # 3. Plotar gráfico de evolução
    plt.figure(figsize=(14, 7))
    
    # Gráfico de barras empilhadas
    if len(rp_evolucao.columns) > 1:
        rp_evolucao.plot(kind='bar', stacked=True, width=0.8, ax=plt.gca())
        plt.title('Evolução dos Restos a Pagar por Modalidade (2019-2025)', pad=20)
    else:
        rp_evolucao.plot(kind='bar', width=0.6, color='coral', ax=plt.gca())
        plt.title('Evolução dos Restos a Pagar (2019-2025)', pad=20)
    
    plt.ylabel('Valor (R$)')
    plt.xlabel('Ano')
    plt.gca().yaxis.set_major_formatter(formatter)
    plt.xticks(rotation=45)
    
    # Adicionar rótulos de valor
    for p in plt.gca().patches:
        width, height = p.get_width(), p.get_height()
        if height > 0:
            x, y = p.get_xy()
            plt.gca().annotate(f'{height/1e6:.1f}M', 
                             (x + width/2, y + height/2), 
                             ha='center', va='center',
                             fontsize=8)
    
    plt.grid(axis='y', linestyle='--', alpha=0.7)
    plt.legend(title='Modalidade', bbox_to_anchor=(1.05, 1))
    plt.tight_layout()
    plt.show()
    
    # 4. Gráfico de linha complementar
    plt.figure(figsize=(14, 7))
    for col in rp_evolucao.columns:
        plt.plot(rp_evolucao.index.astype(str), rp_evolucao[col]/1e6, 
                marker='o', label=col, linewidth=2.5)
    
    plt.title('Evolução Anual dos Restos a Pagar (2019-2025)')
    plt.ylabel('Valor (R$ milhões)')
    plt.xlabel('Ano')
    plt.grid(True)
    plt.legend(title='Modalidade')
    plt.tight_layout()
    plt.show()
    
else:
    print("Não foram encontrados dados de Restos a Pagar nos relatórios.")
    print("Contas disponíveis no RGF:")
    print(rgf['conta'].unique())
```

    Categorias encontradas de Restos a Pagar: <ArrowStringArray>
    ['(-) Restos a Pagar Processados']
    Length: 1, dtype: str



    
![png](output_49_1.png)
    



    
![png](output_49_2.png)
    


**Fontes:**

https://siconfi.tesouro.gov.br/siconfi/pages/public/conteudo/conteudo.jsf?id=55303

https://www.tesourotransparente.gov.br/temas/contabilidade-e-custos/relatorios-contabeis-e-fiscais-de-estados-df-e-municipios

https://github.com/tchiluanda/rsiconfi

https://gist.github.com/fernandobarbalho/61778bc58ad44735f116de94973c165b

https://siconfi.tesouro.gov.br/siconfi/pages/public/arquivo/conteudo/Cartilha_do_Finbra_2023.pdf


```python

```
