

不整地走行は出力値がX、Y方向の移動量であるため、2次元ガウス分布を考える。

$f_{\mathbf {X} } = {\frac {\exp \left(-{\frac {1}{2}}({\mathbf {x} }-{\boldsymbol {\mu }})^{\mathrm {T} }{\boldsymbol {\Sigma }}^{-1}({\mathbf {x} }-{\boldsymbol {\mu }})\right)}{\sqrt {(2\pi )^{2}|{\boldsymbol {\Sigma }}|}}}$

これの負の対数尤度を取ると、以下のようになる。

$-log(f_{\mathbf {X} }) = log({\sqrt {(2\pi )^{2}|{\boldsymbol {\Sigma }}|}}) + {\frac {1}{2}}({\mathbf {x} }-{\boldsymbol {\mu }})^{\mathrm {T} }{\boldsymbol {\Sigma }}^{-1}({\mathbf {x} }-{\boldsymbol {\mu }})$

したがって、下式を損失関数とする。

$log({(2\pi )^{2}|{\boldsymbol {\Sigma }}|}) + ({\mathbf {x} }-{\boldsymbol {\mu }})^{\mathrm {T} }{\boldsymbol {\Sigma }}^{-1}({\mathbf {x} }-{\boldsymbol {\mu }})$