memo

* f217a68 Decay "array of T" to "pointer to T".


* https://github.com/rui314/9cc/commit/db4021b9ae6124e7e47c4f6efc841d1e71b1ce7b
  * グローバルにlvarsがあるからoffsetがちゃんと計算されているけど、一番最初のは誤るか？要チェック。

* https://github.com/kawakami-o3/rcc/commit/0b5563eba8e9592d26783370d08ce2b6b2f8f26c
  * Rc<RefCell<>> 置き換えつらかった
  * たしかVarでも同じように結構な書き換えをやったはず
  * 変更がこれだけ多いとミスも混入するのでデバッグが大変
  * 実際に不必要な処理をコピペで追加して探し当てるのに苦労した(switch in gen_ir)