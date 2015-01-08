DesignPattern
====================
#オブザーバーパターン(Observer Pattern)
オブザーバーパターンの概要を以下に記す。

```Python
# オブザーバークラス.
#   更新があった場合, 通知を受け取るクラス.
#   抽象クラス.
#   インスタンスは作成しないこと.
class Observer(object):
    def update(self, modifier=None):
        raise NotImplementedError
```

```Python
# サブジェクトクラス.
#   更新があった場合, 通知するクラス.
class Subject(object):
    def __init__(self):
        self._observerList = []

    # Observerを登録する.
    def attach(self, observer):
        if not observer in self._observerList:
            self._observerList.append(observer)

    # Observerへ通知を更新.
    def notify(self, modifier=None):
        for observer in self._observerList:
            if observer != modifier:
                observer.update(self)
```
