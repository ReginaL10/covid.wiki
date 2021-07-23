import  {  createGlobalStyle  }  de  'styled-components'
importar  CovidImg  de  '../../assets/images/covid.jpg'

const  globalStyle  =  createGlobalStyle `
  * {
    esboço: nenhum;
    dimensionamento da caixa: caixa de borda;
  }
  corpo {
    altura da linha: normal;
  }
  html, body {
    largura: 100%;
    altura mínima: 100%;
    display: flex;
    preenchimento: 0;
    margem: 0;
  }
  #raiz {
    plano de fundo: url ( $ { CovidImg } );
    altura: 100%;
    largura: 100%;
    tamanho do fundo: capa;
    posição de fundo: centro central;
  }
  .mb-2 {
    margin-bottom: 16px;
  }
  .pt-2 {
    acolchoamento superior: 16px;
  }
  .cursor {
    cursor: ponteiro;
  }
`

exportar  globalStyle padrão 