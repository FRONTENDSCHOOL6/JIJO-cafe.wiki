# 15지조💪 최적화 일지

<br />

## 🧙 이미지 최적화

<hr />

**LazyImage 컴포넌트**

- 해당 컴포넌트를 만들어 기존 <img>태그들을 전부 <LazyImage>로 교체해, 사용자가 해당 이미지들에 대한 지연로딩을 설정하였다

```jsx
import {useEffect} from "react";
import {useRef} from "react";

function LazyImage() {
  const [isLoading, setLoading] = useState(false);

  const imgRef = useRef(null);
  const observer = useRef();

  const intersectionObserver = (entries, io) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        io.unobserve(entry.target);
        setLoading(true);
      }
    });
  };

  useEffect(() => {
    observer.current = new IntersectionObserver(intersectionObserver);
    imgRef.current && observer.current.observe(imgRef.current);
  }, []);

  return <img ref={imgRef} src={isLoading ? src : null} />;
}

export default LazyImage;
```

**이미지 확장자 변경**

- 기존 PocketHost 서버에 올라와 있던 `.jpg` 확장자명을 가지고 있는 이미지들을 `.webp`파일로 변형 후 업로드하였다.

![image](https://github.com/FRONTENDSCHOOL6/JIJO-cafe/assets/122072365/aaf05654-95f6-4864-994b-00b87f799a31)


<br />

## 🍩 폰트 최적화

**기존에 정의 되어있었던 폰트 정의**

```jsx
@layer base {
  html {
    **font-family: Pretendard;
    font-size: 1rem;**

    @screen tablet {
      font-size: 0.875rem;
    }

    @screen mobile {
      font-sizep: 0.75rem;
    }
  }
}
```

**폰트 최적화**

- font-display: swap을 사용해 웹 폰트가 다운로드 되기전에 기본 폰트로 글꼴을 보여주고, 다운로드가 완료되면 웹 폰트로 교체하도록 설정
- CDN으로 경로를 지정해 브라우저가 해당 파일을 캐싱할 수 있도록 지정

```jsx
@layer base {
  html {
    font-family: Pretendard;
    **src: url("https://cdn.jsdelivr.net/gh/Project-Noonnu/noonfonts_2107@1.1/Pretendard-Regular.woff")**
      format("woff");
    font-size: 1rem;
    **font-display: swap;**

    @screen tablet {
      font-size: 0.875rem;
    }

    @screen mobile {
      font-sizep: 0.75rem;
    }
  }
}
```

<br />

## 🚣‍♀️ 코드분할

<hr />

**기존 routes의 import 구문을 Lazy로 변환**

```jsx
📝 routes.jsx

import {lazy} from "react";

const RootLayout = lazy(() => import("@/layout/RootLayout"));
const Cart = lazy(() => import("@/views/Cart"));
const Customer = lazy(() => import("@/views/Customer"));
const Drink = lazy(() => import("@/views/Drink"));
const Event = lazy(() => import("@/views/Event"));
const EventDetail = lazy(() => import("@/views/EventDetail"));
const Faq = lazy(() => import("@/views/Faq"));
const FindStore = lazy(() => import("@/views/FindStore"));
const Food = lazy(() => import("@/views/Food"));
const Main = lazy(() => import("@/views/Main/Main"));
const Notice = lazy(() => import("@/views/Notice"));
const NoticeCreate = lazy(() => import("@/views/NoticeCreate"));
const NoticeDetail = lazy(() => import("@/views/NoticeDetail"));
const NoticeUpdate = lazy(() => import("@/views/NoticeUpdate"));
const Product = lazy(() => import("@/views/Product"));
const SignUp = lazy(() => import("@/views/SignUp"));**
import {Route} from "react-router-dom";
import {createRoutesFromElements} from "react-router-dom";
import {createBrowserRouter} from "react-router-dom";
```

**App 내에서 Suspense로 래핑**

```jsx
function App() {
  return (
    <>
      <HelmetProvider>
        <QueryClientProvider client={queryClient}>
          <RouterProvider router={router}>
            <Suspense fallback={<JiJoSpinner />}
              <h1 className="bg-zinc-200">151515지조</h1>
            </Suspense>
          </RouterProvider>
          <ReactQueryDevtools initialIsOpen={true} />
        </QueryClientProvider>
      </HelmetProvider>
      <Toaster />
    </>
  );
}
```

<br />

## 🍲 Vite 환경에서 텍스트 압축

<hr />

**`vite-plugin-compress`설치**

- 빌드 후의 결과물을 gzip 또는 borotli로 압축하여 배포 파일의 크기를 줄일 수 있다

**vite.config.js에서 설정**

```jsx
import viteCompression from "vite-plugin-compression";

plugins: [
    react(),
    jsconfigPath(),
    // 청크(chunk) 파일 생성 플러그인 구성
    splitVendorChunkPlugin(),
    // 이미지 최적화 플러그인 구성
    viteImagemin({
      plugins: {
        jpg: imageminMozjpeg(),
        png: imageminPngQuant(),
        gif: imageminGifSicle(),
        svg: imageminSvgo(),
      },
      makeWebp: {
        plugins: {
          jpg: imageminWebp(),
          png: imageminWebp(),
        },
      },
    }),
    // HTML 플러그인 구성
    createHtmlPlugin({
      minify: !isDev,
      inject: {
        data: {
          kakaoJsKey: envLoad.VITE_KAKAO_JS_KEY,
        },
      },
    }),
    **viteCompression(),**
  ],
```

<br />

## 🌅 라이브러리 최적화

<hr />

 **react-icons 번들파일 최적화**

**react-icons는 번들 용량이 매우 크다**

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/272b012a-e87d-473c-b817-b18213680590/5cad8f89-0dd7-44d7-8223-2a05fd13c9ed/Untitled.png)

**대신에 @react-icons/all-files 설치**

- 아이콘 별로 자바스크립트 파일을 별도로 가지고 있기 때문에,
- 빌드 시 트리쉐이킹 방식으로 더 적은 크기의 chunk를 만들 수 있다.

```jsx
$ pnpm i -D @react-icons/all-files
```

**기존 임포트했던 코드**

```jsx
**import {AiFillEyeInvisible} from "react-icons/ai";**

function EyeClosed({...props}) {
  return (
    <>
      <AiFillEyeInvisible
        color="#181818"
        size="1.5rem"
        type="button"
        cursor="pointer"
        role="button"
        aria-label="비밀번호 보기"
        {...props}
      />
    </>
  );
}

export default EyeClosed;pnpm add -D @react-icons/all-files
```

**@react-icons/all-files 후 import 경로 수정**

```jsx
**import {AiFillEyeInvisible} from "@react-icons/all-files/ai/AiFillEyeInvisible";**
function EyeClosed({...props}) {
  return (
    <>
      <AiFillEyeInvisible
        color="#181818"
        size="1.5rem"
        type="button"
        cursor="pointer"
        role="button"
        aria-label="비밀번호 보기"
        {...props}
      />
    </>
  );
}

export default EyeClosed;
```


**build/rollupOptions/output/manualChunks에서 라이브러리 청크**



**`rollupOptions.output.manualChunks`에서 관심사별로 라이브러리 추가**

- `manualChunks` 옵션은 Rollup 번들러의 설정 옵션 중 하나로, 이를 통해 개발자가 직접 청크(chunk)를 어떻게 분할할지 정의할 수 있다

```jsx

export default defineConfig({
  plugins: [
    react(),
    jsconfigPath(),
    // 청크(chunk) 파일 생성 플러그인 구성
    splitVendorChunkPlugin(),
    // 이미지 최적화 플러그인 구성
    viteImagemin({
      plugins: {
        jpg: imageminMozjpeg(),
        png: imageminPngQuant(),
        gif: imageminGifSicle(),
        svg: imageminSvgo(),
      },
      makeWebp: {
        plugins: {
          jpg: imageminWebp(),
          png: imageminWebp(),
        },
      },
    }),
    // HTML 플러그인 구성
    createHtmlPlugin({
      minify: !isDev,
      inject: {
        data: {
          kakaoJsKey: envLoad.VITE_KAKAO_JS_KEY,
        },
      },
    }),
    viteCompression(),
  ],

  css: {
    devSourcemap: true,
    modules: {
      generateScopedName: isDev
        ? "[name]_[local]__[hash:base64:5]"
        : "[hash:base64:4]",
    },
  },

  // 빌드 시, 청크 파일 생성 매뉴얼 구성
  build: {
    rollupOptions: {
      plugins: [
        visualizer({
          open: true,
          gzipSize: true,
          brotliSize: true,
        }),
      ],
	  **output: {
        manualChunks: {
          react: ["react", "react-dom", "zustand", "@tanstack/react-query"],
          reactRouter: ["react-router-dom"],
          animations: ["framer-motion", "gsap", "aos"],
          swiperBundle: ["swiper"],
        },
      },**
    },
  },
});
```