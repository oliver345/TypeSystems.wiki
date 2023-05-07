Insertion sort felbontása 

shallow insertion sort impl

compare performance: shallow <-> deep  , e.g. on LE

* LE 30 25 ==> False
* LE 25 30 ==> True
* LE 35 25 ==> False
* LE 25 35 ==> ...   shallow: 3:44

[TypeSystemStats.xlsx](https://github.com/oliver345/TypeSystems/files/10249120/TypeSystemStats.xlsx)

...........
Konz:

* B = ((S (K S)) K)
* C = ((S ((S (K ((S (K S)) K))) S)) (K K))
* add = ((((S ((S (K ((S (K S)) K))) S)) (K K)) Rec) (K Succ))
* mul = ((((S (K S)) K) (Rec ZERO)) ((((S (K S)) K) K) ((((S ((S (K ((S (K S)) K))) S)) (K K)) Rec) (K Succ))))
* fac = ((Rec (Succ ZERO)) ((((S (K S)) K) ((((S (K S)) K) (Rec ZERO)) ((((S (K S)) K) K) ((((S ((S (K ((S (K S)) K))) S)) (K K)) Rec) (K Succ))))) Succ))

* case=C (B B Rec) (B K)
* iter=C (B B Rec) K
* le=iter (K True) (case False)

Definition stored:
case = C (B B Rec) (B K)
iter=C (B B Rec) K
Definition stored:
iter = C (B B Rec) K
le=iter (K True) (case False)
Definition stored:
le = iter (K True) (case False)