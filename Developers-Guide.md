# Developer's Guide

ここでは、新たに分子力場を追加するための説明をします。

## 新規な結合長ポテンシャル

結合長にかかるポテンシャルとして、新規な関数を導入したいとしましょう。例えば、結合距離`r`に対して以下のような関数を使ってみることにします。

`V(r) = k * (r - r_0)^4`

結合長に関する相互作用はすでに実装されているので（詳細は[Design](https://github.com/ToruNiina/Mjolnir/wiki/Mjolnir-Design)を参照）、必要なのはこの関数系を表現する`Potential`クラスだけです。そしてそのクラスは、この関数のパラメータを格納し、関数の値とその微分の値を計算できる必要があります。

### ポテンシャルの実装

クラスを作るに当たって、異なる実数値型のために複数回同じコードを書かなくて済むように、`template`パラメータを受け取る準備をしましょう。Mjolnirでは、それらのパラメータは`Traits`クラスとして一括で渡されるため、それを一つ受け取って、その中で定義されている型のエイリアスを宣言しておきます。

```cpp
template<typename traitsT>
class QuarticPotential
{
  public:
    typedef typename traitsT::real_type real_type;
};
```

エイリアスを宣言する主な理由は、今後メンバ関数やメンバ変数の定義で`real_type`を使う時にいちいち`traitsT::`と書きたくないからです。

この関数はパラメータを2つ取ります。`k`と`r_0`です。なので、それを持たせましょう。それらを初期化するコンストラクタも作っておきましょう。

```cpp
template<typename traitsT>
class QuarticPotential
{
  public:
    typedef typename traitsT::real_type real_type;

    QuarticPotential(const real_type k, const real_type r_0)
        : k_(k), r_0_(r_0)
    {}

  private:
    real_type k_, r_0_;
};
```

では、いよいよ本題に入ります。この関数の値を計算させましょう。あと、微分もできるようにする必要があります。

これらの関数はポテンシャルのパラメータを変えたりしませんから、`const`をつけておきます。また、例外を投げることもないので、`noexcept`もつけておきます。

```cpp
template<typename traitsT>
class QuarticPotential
{
  public:
    typedef typename traitsT::real_type real_type;

    QuarticPotential(const real_type k, const real_type r_0)
        : k_(k), r_0_(r_0)
    {}

    // 変数 r に対して、k * (r-r0)^4 の値を計算する
    real_type potential(const real_type r) const noexcept
    {
        const real_type dr = r - r_0_;
        const real_type dr2 = dr * dr;
        return k_ * dr2 * dr2;
    }

    // 変数 r に対して、ポテンシャルの微分 4k * (r-r0)^3 の値を計算する
    real_type derivative(const real_type r) const noexcept
    {
        const real_type dr = r - r_0_;
        return 4 * k_ * dr * dr * dr;
    }

  private:
    real_type k_, r_0_;
};
```

残りは、系全体のパラメータ（温度やイオン濃度など）が変化した時のための`update`関数と、このポテンシャルの名前を取得するための`name`関数だけです。今回はこれらの関数は特に何もしないので、そのまま書いてしまいましょう。

```cpp
template<typename traitsT>
class QuarticPotential
{
  public:
    typedef typename traitsT::real_type real_type;

    QuarticPotential(const real_type k, const real_type r_0)
        : k_(k), r_0_(r_0)
    {}

    // 変数 r に対して、k * (r-r0)^4 の値を計算する
    real_type potential(const real_type r) const noexcept
    {
        const real_type dr = r - r_0_;
        const real_type dr2 = dr * dr;
        return k_ * dr2 * dr2;
    }

    // 変数 r に対して、ポテンシャルの微分 4k * (r-r0)^3 の値を計算する
    real_type derivative(const real_type r) const noexcept
    {
        const real_type dr = r - r_0_;
        return 4 * k_ * dr * dr * dr;
    }

    void update(const System<traitsT>&, const real_type) const noexcept {return;}
    const char* name() const noexcept {return "Quartic";}

  private:
    real_type k_, r_0_;
};
```

あとは、必要なincludeファイル（`<mjolnir/core/System.hpp>`と、他にもし必要なら`<cmath>`などです）と、`namespace mjolnir`、そしてInclude guardを追加して完成です。
このようなクラスの実例には、例えば`mjolnir/potential/local/HarmonicPotential.hpp`を見てください。

### ファイル入力

次は、入力ファイルからこのポテンシャルを指定できるようにしましょう。
そのためには、`mjolnir/input/read_potential.hpp`と、`mjolnir/input/read_interaction.hpp`を編集する必要があります。

`read_potential.hpp`では、それぞれのポテンシャルのパラメータを読むための方法が定義されています。`read_interaction.hpp`では、`BondLengthInteraction`などが、使うポテンシャルの名前を読み、`read_potential.hpp`で定義されている関数を呼び出しています。

ではまず`read_interaction.hpp`で、`BondLengthInteraction`と`QuarticPotential`の組み合わせを読み込めるようにしましょう。
`mjolnir/input/read_interaction.hpp`を好きなエディタで開いてみてください。最初に様々なポテンシャルを`include`していますが、コード部分に入るとすぐに、以下のような関数が見つかると思います。

```cpp
template<typename traitsT>
std::unique_ptr<LocalInteractionBase<traitsT>>
read_bond_length_interaction(
    const typename LocalInteractionBase<traitsT>::connection_kind_type kind,
    const toml::Table& local)
{
    // TOMLテーブル内のpotential名を取り出す
    const auto potential = toml::get<std::string>(
            toml_value_at(local, "potential", "[forcefield.local]"));

    if(potential == "Harmonic")
    {
        using potential_t = HarmonicPotential<traitsT>;
        // read_potential.hppで定義されているread_harmonic_potentialを呼び出す
        return make_unique<BondLengthInteraction<traitsT, potential_t>>(
            kind, read_harmonic_potential<traitsT, 2>(local));
    }
    else if
    ...
```

この関数はTOMLファイルのテーブル（`toml::Table`）を受け取って、ポテンシャルの名前を受け取り、適切な関数を読んでいます。なので、追加したいポテンシャルの名前を決め（今回は`Quartic`にします）、同様の分岐を`else if`の中に付け加えてください。

```cpp
    else if(potential == "Quartic")
    {
        using potential_t = QuarticPotential<traitsT>;
        return make_unique<BondLengthInteraction<traitsT, potential_t>>(
            kind, read_quartic_potential<traitsT, 2>(local));
    }
```

続いて、`read_potential.hpp`で実際にパラメータを読む関数を付け足しましょう。

To be written