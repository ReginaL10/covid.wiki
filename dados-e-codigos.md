# APP.js
import  React  from  'react' ;
importar  {  StylesProvider  }  de  '@ material-ui / styles'
importar  {  CssBaseline  }  de  '@ material-ui / core'
import  GlobalStyle  de  './commons/styles/global-style'
import  Main  from  './containers/Main'

function  App ( )  {
  return  (
    < StylesProvider  injectFirst >
      < CssBaseline  / >
      < GlobalStyle  / >
      < Principal  / >
    < / StylesProvider >
  ) ;
}

exportar  aplicativo padrão  ;

# 
api.js

const  path  =  'https://coronavirus-19-api.herokuapp.com/countries'

const  headers  =  {
  método : 'get' ,
  modo : 'cors' ,
  cache : 'default'
}

function  getCountry ( country )  {
  return  fetch ( ` $ { path } / $ { country } ` ,  cabeçalhos )
    . então ( ( resposta )  =>  resposta . json ( ) )
}

export  default  {
  getCountry
}

# index.js

import  React  from  'react' ;
importar  ReactDOM  de  ' react -dom' ;
importar  aplicativo  de  './App' ;
import  *  as  serviceWorker  de  './serviceWorker' ;

ReactDOM . render (
  < React . StrictMode >
    < App  / >
  < / React . StrictMode > ,
  documento . getElementById ( 'root' )
) ;

// Se você deseja que seu aplicativo funcione offline e carregue mais rápido, você pode alterar
// cancele o registro () para registrar () abaixo. Observe que isso vem com algumas armadilhas.
// Saiba mais sobre service workers: https://bit.ly/CRA-PWA
serviceWorker . registrar ( ) ;

# codigo opcional para registro

// Este código opcional é usado para registrar um service worker.
// register () não é chamado por padrão.

// Isso permite que o aplicativo carregue mais rápido em visitas subsequentes na produção e dá
// possui recursos off-line. No entanto, também significa que os desenvolvedores (e usuários)
// só verá atualizações implantadas em visitas subsequentes a uma página, depois de todo o
// as guias existentes abertas na página foram fechadas, desde que previamente armazenadas em cache
// recursos são atualizados em segundo plano.

// Para saber mais sobre os benefícios deste modelo e instruções sobre como
// opt-in, leia https://bit.ly/CRA-PWA

const  isLocalhost  =  Boolean (
  janela . localização . hostname  ===  'localhost'  ||
    // [:: 1] é o endereço de host local IPv6.
    janela . localização . hostname  ===  '[:: 1]'  ||
    // 127.0.0.0/8 são considerados host local para IPv4.
    janela . localização . hostname . combinar (
      / ^ 127 (?: \. (?: 25 [ 0-5 ] | 2 [ 0-4 ] [ 0-9 ] | [ 01 ] ? [ 0-9 ] [ 0-9 ] ? ) ) { 3 } $ /
    )
) ;

 registro de função de  exportação ( config ) { 
  if  ( processo . env . NODE_ENV  ===  'produção'  &&  'serviceWorker'  no  navegador )  {
    // O construtor de URL está disponível em todos os navegadores que suportam SW.
    const  publicUrl  =  novo  URL ( processo . env . PUBLIC_URL ,  janela . localização . href ) ;
    if  ( publicUrl . origin  ! ==  window . location . origin )  {
      // Nosso service worker não funcionará se PUBLIC_URL estiver em uma origem diferente
      // de onde nossa página é veiculada. Isso pode acontecer se um CDN for usado para
      // servir ativos; consulte https://github.com/facebook/create-react-app/issues/2374
      retorno ;
    }

    janela . addEventListener ( 'load' ,  ( )  =>  {
      const  swUrl  =  ` $ { processo . env . PUBLIC_URL } / service-worker.js` ;

      if  ( isLocalhost )  {
        // Isso está sendo executado no localhost. Vamos verificar se um service worker ainda existe ou não.
        checkValidServiceWorker ( swUrl ,  config ) ;

        // Adicione algum registro adicional ao localhost, apontando os desenvolvedores para o
        // documentação do trabalhador de serviço / PWA.
        navegador . serviceWorker . pronto . então ( ( )  =>  {
          console . log (
            'Este aplicativo da web está sendo servido em cache primeiro por um serviço'  +
              'trabalhador. Para saber mais, visite https://bit.ly/CRA-PWA '
          ) ;
        } ) ;
      }  else  {
        // Não é localhost. Basta registrar o prestador de serviço
        registerValidSW ( swUrl ,  config ) ;
      }
    } ) ;
  }
}

function  registerValidSW ( swUrl ,  config )  {
  navegador . serviceWorker
    . registrar ( swUrl )
    . então ( registro  =>  {
      registro . onupdatefound  =  ( )  =>  {
        const  installationWorker  =  registro . instalando ;
        if  ( installationWorker  ==  null )  {
          retorno ;
        }
        installWorker . onstatechange  =  ( )  =>  {
          se  ( installingWorker . Estado  ===  'instalado' )  {
            if  ( navigator . serviceWorker . controller )  {
              // Neste ponto, o conteúdo pré-armazenado atualizado foi buscado,
              // mas o service worker anterior ainda servirá o mais antigo
              // conteúdo até que todas as guias do cliente sejam fechadas.
              console . log (
                'Novo conteúdo está disponível e será usado quando todos'  +
                  'guias para esta página são fechadas. Veja https://bit.ly/CRA-PWA. '
              ) ;

              // Execute callback
              if  ( config  &&  config . onUpdate )  {
                config . onUpdate ( registro ) ;
              }
            }  else  {
              // Neste ponto, tudo foi pré-armazenado.
              // É o momento perfeito para exibir um
              // "O conteúdo é armazenado em cache para uso offline." mensagem.
              console . log ( 'O conteúdo é armazenado em cache para uso offline.' ) ;

              // Execute callback
              if  ( config  &&  config . onSuccess )  {
                config . onSuccess ( registro ) ;
              }
            }
          }
        } ;
      } ;
    })
    . pegar ( erro  => {
      console . erro ( 'Erro durante o registro do service worker:' ,  erro ) ;
    } ) ;
}

function  checkValidServiceWorker ( swUrl ,  config )  {
  // Verifique se o service worker pode ser encontrado. Se não for possível recarregar a página.
  fetch ( swUrl ,  {
    cabeçalhos : {  'Service-Worker' : 'script'  } ,
  } )
    . então ( resposta  =>  {
      // Certifique-se de que o service worker exista e de que realmente estamos obtendo um arquivo JS.
      const  contentType  =  response . cabeçalhos . get ( 'content-type' ) ;
      se  (
        resposta . status  ===  404  ||
        ( contentType  ! =  null  &&  contentType . indexOf ( 'javascript' )  ===  - 1 )
      )  {
        // Nenhum trabalhador de serviço encontrado. Provavelmente um aplicativo diferente. Recarregue a página.
        navegador . serviceWorker . pronto . então ( registro  =>  {
          registro . cancelar o registro ( ) . então ( ( )  =>  {
            janela . localização . reload ( ) ;
          } ) ;
        } ) ;
      }  else  {
        // Service worker encontrado. Prossiga normalmente.
        registerValidSW ( swUrl ,  config ) ;
      }
    } )
    . catch ( ( )  =>  {
      console . log (
        'Nenhuma conexão de internet encontrada. O aplicativo está sendo executado no modo offline. '
      ) ;
    } ) ;
}

export  function  unregister ( )  {
  if  ( 'serviceWorker'  no  navegador )  {
    navegador . serviceWorker . pronto
      . então ( registro  =>  {
        registro . cancelar o registro ( ) ;
      } )
      . pegar ( erro  =>  {
        console . de erro ( erro . mensagem ) ;
      } ) ;
  }
}

# teste

// jest-dom adiciona matchers jest customizados para declaração em nós DOM.
// permite que você faça coisas como:
// expect (element) .toHaveTextContent (/ react / i)
// saiba mais: https://github.com/testing-library/jest-dom
import  '@ testing-library / jest-dom / extend-expect' ;

