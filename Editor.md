Potentielle Frameworks für den Editor:
- [0] https://archive.codeplex.com/?p=graphsharp (abhängig von QuickGraph + Support von async/await)
- [1] https://github.com/microsoft/automatic-graph-layout (letzter commit vor 7 Tagen)
- [2] https://archive.codeplex.com/?p=quickgraph (100% C#)
- [3] https://www.codeproject.com/articles/29518/a-graph-tree-drawing-control-for-wpf?fid=1526819&df=90&mpp=25&sort=Position&view=Normal&spc=Relaxed&select=2737790&fr=41&prof=True

Anleitung zum selber implementieren:
- https://rachel53461.wordpress.com/2014/04/20/algorithm-for-drawing-trees/

Layout-Algorithmen:
- Spring-Electric Force Directed Placement algorithm as explained in Efficient and High Quality Force-Directed Graph Drawing by Yifan Hu.
- **Buchheim Tree Drawing**
- Spring/Repulsion Model
- Stress Majorization
- Spectral Layout Algorithm
- **Reingold-Tilford algorithm** (implementiert durch [3])

Anforderungen an den Editor:
- Darstellung von Baumstrukturen 
- Eingabe der nötigen Daten

Benötigte Daten für einen Faktorbaum:
- Faktortyp (Parallel/Alternativ/ArrayValue/Intervall)
- Faktorname
- Faktorwertebereich
