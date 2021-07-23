<h3>index.js </h3>
import  React ,  {  memo ,  useState ,  useCallback ,  useEffect  }  de  ' react '
importar  Api  de  '../../api'
import  Board  from  './components/Board'
import  Panel  from  './components/Panel'
importar  {  ContainerStyled  }  de  './style'

function  Main ( )  {
  const  [ data ,  setData ]  =  useState ( { } )
  const  [ país ,  setCountry ]  =  useState ( 'brasil' )
  const  updateAt  =  new  Date ( ) . toLocaleString ( )

  const  getCovidData  =  useCallback ( ( country )  =>  {
    Api . getCountry ( country )
      . então ( dados  =>  setData ( dados ) )
  } ,  [ ] )

  useEffect ( ( )  =>  {    
    getCovidData ( país )
  } ,  [ getCovidData ,  country ] )

  const  handleChange  =  ( { target } )  =>  {
    const  country  =  target . valor
    setCountry ( país )
  }

  return  (
    < ContainerStyled >
      < div  className = "mb-2" >
        < Painel
          dados = { dados }
          updateAt = { updateAt }
          onChange = { handleChange }
          país = { país }
          getCovidData = { getCovidData }
        / >
      < / div >
      < Dados do tabuleiro  = { data } / > 
      
    < / ContainerStyled >
  )
}

exportar  memorando padrão  ( principal )

<h3>stilo.js </h3>
importar  estilizado  de  'componentes estilizados'

export  const  ContainerStyled  =  estilizado . div `
  preenchimento: 20px;
  margem: 0 automático;
  largura máxima: 1024 px;

<h3>board </h3>
import  React ,  {  memo  }  de  'react'
importar  PropTypes  de  'prop-types'
import  {  Grid ,  Skeleton  }  from  '../../../components'
importar  cartão  de  './Card'

function  Board ( { data } )  {
  const  { casos , todayDeaths , recuperados , mortes , todayCases }  =  dados

  const  getValue  =  ( value )  =>  value ? valor : < Skeleton  variant = "text"  width = { 182 }  height = { 60 }  / >

  return  (
    < Espaçamento do contêiner da grade  = { 4 } > 
      < Item da grade  xs = { 12 } md = { 3 } >  
        < Card  value = { getValue ( cases ) }  label = "Total de casos"  color = "# 5d78ff"  / >
      < / Grid >
      < Item da grade  xs = { 12 } md = { 3 } >  
        < Card  value = { getValue ( todayDeaths ) }  label = "Óbitos hoje"  color = "# F7B829"  / >
      < / Grid >
      < Item da grade  xs = { 12 } md = { 3 } >  
        < Card  value = { getValue ( todayCases ) }  label = "Casos hoje"  color = "# 000"  / >
      < / Grid >
      < Item da grade  xs = { 12 } md = { 3 } >  
        < Card  value = { getValue ( mortes ) }  label = "Total de mortos"  color = "# E95078"  / >
      < / Grid >
      < Item da grade  xs = { 12 } md = { 3 } >  
        < Cartão  valor = { getValue ( recuperado ) }  etiqueta = "Total de recuperados"  cor = "# 67C887"  / >
      < / Grid >
    < / Grid >
  )
}

exportar  memorando padrão  ( Quadro )

<h3> card</h3>
import  React ,  {  memo  }  de  'react'
importar  PropTypes  de  'prop-types'
importar  {  Card  as  CardUI  }  de  '../../../components'
import  {
  LabelStyled ,
  ValueStyled ,
  CardContentStyled
}  de  './style'

 cartão de função ( { valor , rótulo , cor } )  {
  return  (
    < CardUI >
      < CardContentStyled  color = { color } >
        < ValueStyled > { value } < / ValueStyled >
        < LabelStyled > { label } < / LabelStyled >
      < / CardContentStyled >
    < / CardUI >
  )
}

exportar  memorando padrão  ( cartão )

<h3>Painel.jsx </h3>
import  React ,  {  memo  }  de  'react'
importar  RefreshIcon  de  '../../../assets/images/refresh.svg'
import  {  Card ,  Typography ,  Button ,  Select ,  MenuItem  }  from  '../../../components'
importar  PAÍSES  de  '../../../commons/constants/countries'
import  {  CardPanelContentStyled ,  ItemStyled  }  de  './style'

const  navigatorHasShare  =  navigator . compartilhar

function  Panel ( { updateAt , onChange , data , country , getCoviddata } )  {
  const  { casos , recuperados , mortes , todayCases , todayDeaths }  =  dados

  const  renderCountries  =  ( country ,  index )  =>  (
    < MenuItem  key = { `country- $ { index } ` }  value = { country . valor } >
      < ItemStyled >
        < div > { country . rótulo } < / div >
        < img  src = { país . flag }  alt = { `País- $ { country . rótulo } ` }  / >
      < / ItemStyled >
    < / MenuItem >
  )

  const  textCovid19  =  `País: $ { country } - recuperados: $ { recovery } `

  const  copyInfo  =  ( )  =>  {
    navegador . prancheta . writeText ( textCovid19 )
  }

  const  shareInfo  =  ( )  =>  {
    navegador . compartilhar ( {
      título : `Dados do Covid19 - $ { country } ` ,
      text : textCovid19 ,
      url : 'https://covid19dio.netlify.app/'
    } )
  }

  const  renderShareButton  =  (
    < div >
      < Button  variant = "  contains " color = "primary"  onClick = { shareInfo } >
        Compartilhar
      < / Botão >
    < / div >
  )

  const  renderCopyButton  =  (
    < div >
      < Button  variant = "contido"  color = "principal"  onClick = { copyInfo } >
        Copiar
      < / Botão >
    < / div >
  )

  return  (
    < Card >
      < CardPanelContentStyled >
        < div >
          < Typography  variant = "h5"  component = "span"  color = "primary" > COVID19 < / Typography >
          < Typography  variant = "h6"  component = "span"  color = "primary" > Painel Coronavírus < / Typography >
          < Typography  variant = "body2"  component = "span"  color = "primary" > Atualizado em: { updateAt } < / Typography >
          < div  className = "pt-2" >
            < Selecione  onChange = { onChange }  valor = { country } >
              { PAÍSES . map ( renderCountries ) }
            < / Select >
          < / div >
        < / div >
        { navigatorHasShare ? renderShareButton : renderCopyButton }
      < / CardPanelContentStyled >
    < / Card >
  )
}

exportar  memorando padrão  ( painel )

<h3>style.js</h3>
importar  estilizado  de  'componentes estilizados'
importar  {  CardContent ,  Typography  }  de  '../../../components'

export  const  LabelStyled  =  styled ( Typography ) `
  peso da fonte: 500;
  tamanho da fonte: 1,5 rem;
`

export  const  ValueStyled  =  styled ( Typography ) `
  peso da fonte: 400;
  tamanho da fonte: 2,5 rem;
`

export  const  CardContentStyled  =  styled ( CardContent ) `
  borda esquerda: sólido 8px $ { ( { color } )  =>  cor  ||  '# 5d78ff' } ;
`

export  const  CardPanelContentStyled  =  styled ( CardContent ) `
  display: flex;
  justify-content: espaço entre;
  preenchimento: 25px;
`

exportar  const  ItemStyled  =  estilizado . div `
  display: flex;
  justify-content: espaço entre;
  largura mínima: 150px;


