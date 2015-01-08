DesignPattern
===========
=========
#オブザーバーパターン(Observer Pattern)
オブザーバーパターンの概要を以下に記す。

##オブザーバーパターン概要
* オブザーバーパターンを使用すると疎結合なアプリケーションを作成可能。   
　(GUIのアプリケーションでよく使用されている。)
* オブザーバーパターンは、「通知者」から「観測者」に状態を通知する。
* オブザーバーパターンのメリットは、観測者は通知を受け取った場合に動作する。  
　(ポーリングしなくともよい。値を取得してくるような設計とすると密な結合となってしまう。)
* 通知者をSubjectクラス、観測者をObserverクラスとする。
* Subjectクラスは、Observerクラスを持つ。
* Subjectクラスは、Observerクラスを複数持ってもよい。  
　この場合、SubjectクラスはすべてのObserverクラスへ通知を行う。


##ObserverクラスのPythonソースコード
```Python
# オブザーバークラス.
#   更新があった場合, 通知を受け取るクラス.
#   抽象クラス.
#   インスタンスは作成しないこと.
class Observer(object):
    def update(self, modifier=None):
        raise NotImplementedError
```
##SubjectクラスのPythonソースコード（一部抜粋）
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
