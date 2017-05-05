

```C#
    interface Functor<A> {
        C fmap<B,C>(Func<A, B> f) where C : Functor<B>;
    }

    class MyList<A> : List<A>, Functor<A> {
        public MyList<B> fmap<B,C>(Func<A,B> f) where C : MyList<B> {
            var list = new MyList<B>();
            foreach (var elem in this) {
                list.Add(f(elem));
            }
            return list;
        }
    }

    class Program
    {
        static void Main(string[] args) {
            MyList<int> alist = new MyList<int>{ 1, 2, 3};
            MyList<string> blist = alist.fmap<string,MyList<string>>(x => { return x.ToString(); });
        }
    }
```