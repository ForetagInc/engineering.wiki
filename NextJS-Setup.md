## Setup NextJS for CSR and SSG

At Foretag we only support NextJS apps that are CSR and SSG.

**To disable CSR and ISR**
```tsx
// App.tsx
import dynamic from 'next/dynamic';

const App = ({ Component, pageProps }: AppProps) => {
    return <Component {...pageProps} />
}

export default dynamic(() => Promise.resolve(App), {
   ssr: false
});
```