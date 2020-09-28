# document

## 目次

* 目次
* Util群
* 逆引き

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
また、Mapとしてオブジェクトを扱う以上、[mapAttr](####mapAttr)と非常に相性が良いです。
RefPropertyControllのRefは子に動的に渡されます。

#### TextReader

このコンポーネントは積極的に用いられるべきUtilです。これは子にinputタグを持つことで、Refに対してinputタグの値のgetterを提供します。  
また、子に渡したRefオブジェクトに対して、HTMLInputElementを渡しさえすればいいので、Refとしてinputタグを引き上げるようなカスタムコンポーネントを子として用いることもできます。  
TextReaderのRefは子に動的に渡されます。

#### WithValidate

このコンポーネントはTextReaderに依存性の高いコンポーネントです。Refとしてgetterを差し出すコンポーネントを子として持つことができます。  
また引き上げたRefに代入された値に対して、渡されたバリデート関数をかけます。  
渡されたRefに対し、渡されたバリデートの結果とバリデートされた値を渡します。
WithValidateのRefは子に動的に渡されます。

#### BaseForm

このコンポーネントは以下のFormInputとFormLabelに完全に依存しています。

### test/dom




### other(pure functions)

#### mapAttr

test

## 逆引き