## 目次

- [目次](#目次)
- [Util群](#util群)
  - [components](#components)
    - [RefFunctionally](#reffunctionally)
    - [RefPropertyControll](#refpropertycontroll)
    - [TextReader](#textreader)
    - [WithValidate](#withvalidate)
    - [form/BaseForm](#formbaseform)
    - [form/FormInput](#formforminput)
    - [form/FormLabel](#formformlabel)
  - [customhook](#customhook)
    - [useAbortableEffect](#useabortableeffect)
    - [useCurrent](#usecurrent)
    - [useDidMounted](#usedidmounted)
    - [useIsMounted](#useismounted)
    - [useOptionalVariable](#useoptionalvariable)
    - [useQuery](#usequery)
    - [useVariable](#usevariable)
  - [test/dom](#testdom)
    - [getElementsFrom](#getelementsfrom)
    - [renderDomFactory](#renderdomfactory)
  - [others (pure functions)](#others-pure-functions)
    - [decideMutableRef](#decidemutableref)
    - [excludeNull](#excludenull)
    - [getPropertyFromNullable](#getpropertyfromnullable)
    - [getRefSetter](#getrefsetter)
    - [isMutableRef](#ismutableref)
    - [mapAttr](#mapattr)
    - [passValueRef](#passvalueref)

## Util群

ここではリポジトリに存在する各Utilに対する簡単な解説やTipsを記述します。

### components

#### RefFunctionally

このコンポーネントはあまり使うべきではないです。なぜなら、受け取ったMutableなRefを（useRefで生成したRefを）RefのSetterに加工するだけのコンポーネントだからです。  
これの乱用は受け取るrefの型の統一を乱し、Refに対する値の渡し方を複雑にします。  
なお、これが生まれた経緯として、RefSetterかクラスコンポーネント用のcreateRefを用いるよう勧告するwarningが出たのでそれをもみ消したい、という要望があります。  
おそらくReactでもファンクショナルコンポーネントが新しいため、それに完全に対応しきれていない部分があるが故のエラーでしょう。いずれこのwarningもRefFunctionallyを用いてもみ消す必要がなくなるでしょうから、このコンポーネントはなるべく使わない方向がよいと思われます。  
なお、RefFunctionallyのRefは子に動的に渡されます。

#### RefPropertyControll

このコンポーネントを頻繁に用いることは推奨されません。これはMutableなRefオブジェクトのみを受けとりますが、本来、それへは直接代入することによって値を渡すべきです。  
このコンポーネントは可変長の子のうち全てに対してRefを渡す目的で作られたものです。複数の子に同じRefオブジェクトを渡してしまうと直接の代入が発生するため、値の上書きが起こります。それを回避するため、Refオブジェクトがもし空であれば空オブジェクトを渡し、更にプロパティとしてRefPropertyControllの子からRefによって引き上げた値を追加します。  
なお、ここでRefオブジェクトに代入された空オブジェクトはMapとして利用されていますが、これはTypeScript標準のMapに対する言語的補完能力が致命的に低いためです。  
また、Mapとしてオブジェクトを扱う以上、[mapAttr](#mapAttr)と非常に相性が良いです。  
RefPropertyControllのRefは子に動的に渡されます。

#### TextReader

このコンポーネントは積極的に用いられるべきUtilです。これは子にinputタグを持つことで、Refに対してinputタグの値のgetterを提供します。  
また、子に渡したRefオブジェクトに対して、HTMLInputElementを渡しさえすればいいので、Refとしてinputタグを引き上げるようなカスタムコンポーネントを子として用いることもできます。  
TextReaderのRefは子に動的に渡されます。

#### WithValidate

このコンポーネントは[TextReader](#textreader)に依存性の高いコンポーネントです。Refとしてgetterを差し出すコンポーネントを子として持つことができます。  
また引き上げたRefに代入された値に対して、渡されたバリデート関数をかけます。  
渡されたRefに対し、渡されたバリデートの結果とバリデートされた値を渡します。  
WithValidateのRefは子に動的に渡されます。

#### form/BaseForm

このコンポーネントは以下の[FormInput](#formFormInput)と[FormLabel](#formFormLabel)に完全に依存しています。  
受け持った子全てに同一のRefオブジェクトを渡します。よって[FormInput](#formFormInput)を用いない場合、Refオブジェクトへの値の代入によって競合がおき、正しく動作しません。また、Refオブジェクトの型は完全にWithValidateによるバリデートを期待しています。  
全ての子から昇ってきたバリデート結果が正しい場合のみ、渡されたsetValuesを叩きます。よってStateとして値を持っているコンポーネントの、StateのsetterをBaseFormに渡した場合、StateはFormが送信可能なときにのみ（バリデートしたとき全て正しい値であるとき）更新されます。これはuseEffectなどの通信部分に依存させるStateとしては最適です。  
全て正しいとき以外はsetErrorsにバリデートの結果のみが渡されますので、それを参考にエラー処理を行ってください。
なお、Inputに関係しないからといって[FormLabel](#formFormLabel)を介さずに直接HTMLElementをBaseFormに子として渡さないでください。Refの値代入による競合が発生し、うまく動かなくなります。

#### form/FormInput

このコンポーネントは[BaseForm](#formBaseForm)の子として用いることができますが、主だって依存はしていません。  
このコンポーネントは[WithValidate](#withvalidate)を利用していますが、バリデート用関数は必須ではありません。プロパティとしてバリデート用関数を渡さなかった場合、自動的に内部の[WithValidate](#withvalidate)へ常にTrueを返す関数が渡されます。  
また、[RefPropertyControll](#refpropertycontroll)も内部で用いているため、同一Refを複数のFormInputで受け取っても値の代入で競合することがありません。
また、FormInputのRefは子に動的に渡されます。

#### form/FormLabel

このコンポーネントは[BaseForm](#formBaseForm)の子として用いることができますが、主だって依存はしていません。  
このコンポーネントは受け取ったRefを子に渡さずに握りつぶします。機能はそれだけです。  
コンポーネントであればRefを受け取らないコンポーネントであってもFormLabelに子として渡すことができます。  
このアダプタコンポーネントが存在する理由として、[BaseForm](#formBaseForm)が子を持ったとき、全ての子にRefを渡してしまうため、HTMLタグを子として渡していると直接RefにHTMLElementの値を代入するが故のRefの競合が起きてしまう、というものがあります。  
主に入力フォーム内のラベルの表示などに用いてください。

### customhook

#### useAbortableEffect

通常の何かしらの変数に依存したロジックと、それとは別にコンポーネントが削除されたときにのみ実行されてほしいcleanup関数を同時に登録するuseEffectのラッパーカスタムフックです。  
通常このカスタムフックはabortableな通信部分を実現されるために利用されます。  
なお、useAbortalbleEffectの第一引数は、[useIsMounted](#useIsMounted)と[useDidMounted](#useDidMounted)の返り値（＝booleanのgetter）が引数として渡されてコールされます。

#### useCurrent

バージョン管理されているStateの値が更新されたとき、そのStateの最新部を取り出し、ついでにメモ化もしておくカスタムフックです。デフォルトでは取り出すインデックスは`state.lengh-1`ですが、引数によって自由に操作することができます。

#### useDidMounted

useEffectの第一引数は、

- 依存している変数が変化したとき
- コンポーネントがマウントされたとき
- コンポーネントが削除されたとき

に実行されます。  
このうちコンポーネントがマウントされたときに実行されるのを回避したいとき、このカスタムフックを用います。このカスタムフックは該当コンポーネントがマウントされたときはfalse、それ以外はtrueを返すgetterを返します。

#### useIsMounted

useEffectの第一引数は、

- 依存している変数が変化したとき
- コンポーネントがマウントされたとき
- コンポーネントが削除されたとき

に実行されます。  
このうちコンポーネントが削除されたときに実行されるのを回避したいとき、このカスタムフックを用います。このカスタムフックは該当コンポーネントが削除されたときはfalse、それ以外はtrueを返すgetterを返します。

#### useOptionalVariable

このカスタムフックは以下のコードを、

```ts
let optional; // nullable
const value = useMemo(() =>
  optional == null
  ? "nullable"
  : optional,
  [optional]
);
```

以下のように書くためのものです。

```ts
let optional;
const value =
  useOptionalVariable(optional, "nullable");
```

#### useQuery

このカスタムフックは、react-router-domの使用を前提にしています。また、Routeコンポートネントに対して渡されたコンポートネント内部でのみ有効に動作します。  
これはURLからクエリ部分を取得し、それをMap Likeなクラスのインスタンスにして返します。

#### useVariable

このカスタムフックは以下のコードを、

```ts
let props;
const value = useMemo(() =>
  props.value,
  [props.value]
);
```

以下のように書くためのものです。

```ts
let optional;
const value =
  useVariable(props.value);
```

### test/dom

#### getElementsFrom

Reactにおけるテストコードを記述する際、DOMを検索するときの可読性の向上を目的としたヘルパー関数です。  
引数としてHTMLElementを受け取り、その要素の子から検索する、検索用クラスのインスタンスを返します。引数を渡さない場合はdocumentから検索する検索用クラスのインスタンスが返されます。  
検索用クラスはメソッドとしてbyTagNameを持ち、タグ名から要素を検索することができます。返り値は、検索結果を格納する拡張配列クラスです。  
拡張配列クラスは通常の配列のメソッドの他にasSingleというメソッドを持ちます。それは配列が持つ要素が一つだった場合にその一つの要素を返すメソッドです。もし配列の要素が複数あったり、逆に一つもなかったりするとエラーをスローします。これによって、検索結果が一つしか得られなかったことを、エラーがスローされていないことによって保証します。  
なお、検索結果の型は検索時のtagの名前によって決定されます。たとえば以下のHTML構成で、

```html
<html>
  <body>
    <div />
  </body>
</html>
```

documentから検索したときの以下の返り値はHTMLDivElementとなります。

```ts
getElementsFrom().byTagName("div").asSingle();
```

#### renderDomFactory

テストにおける、DOMをレンダリングする用の関数を生成するためのヘルパー関数です。これを用いることによって、テストを行う際のレンダー関数の返り値などを統一させやすくなります。  
第二引数はプロパティではなく、プロパティのgetterであることに注意してください。  
これは、レンダリング毎に値を初期化することで複数の単体テストで値を共有してしまう事態を避けるための処置からくる仕様です。
なお、この関数の返り値であるcontainerの型はHTMLElementなので、[getElementsFrom](#getelementsfrom)の引数として渡すことができます。

### others (pure functions)

#### decideMutableRef

typeGuardの簡易版です。  
引数に受け取った値がmutableなRefであることを確定させて返すための関数であって、処理的な部分はありません。  
mutableなRefでなかった場合はエラーをスローします。  
あくまでdecideであってtransでないことに注意してください。

#### excludeNull

typeGuardの簡易版です。

#### getPropertyFromNullable

nullableな変数からあるプロパティを取得したいときに用いる関数ですが、この関数において型を厳密に書くことが難しかったため、やや大雑把な型の定義となっています。

#### getRefSetter

Mutableなrefを渡すとRefのsetterに変換して返す関数です。setterを渡してもそのまま返されます。  
[RefFunctionally](#reffunctionally)のメインロジックでもあります。

#### isMutableRef

mutableなRefかどうか判別するカスタムタイプガードです。

#### mapAttr

引数にとったオブジェクトのプロパティ毎にコールバックを適応する関数です。  
基本的に型としてのキーは保持されますが、Recordをextendsしているような形の型の場合はキーが全てstringで上書きされます。

#### passValueRef

引数にとったRefオブジェクトが関数であってもMutableであっても値を渡す関数です。nullの場合はエラーをスローします。
