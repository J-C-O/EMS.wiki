Potentielle Frameworks für den Editor:
- https://archive.codeplex.com/?p=graphsharp (abhängig von QuickGraph + Support von async/await)
- https://github.com/microsoft/automatic-graph-layout (letzter commit vor 7 Tagen)
- https://archive.codeplex.com/?p=quickgraph (100% C#)

Layout-Algorithmen:
- Spring-Electric Force Directed Placement algorithm as explained in Efficient and High Quality Force-Directed Graph Drawing by Yifan Hu.
- **Buchheim Tree Drawing**
- Spring/Repulsion Model
- Stress Majorization
- Spectral Layout Algorithm

Anforderungen an den Editor:
- Darstellung von Baumstrukturen 
- Eingabe der nötigen Daten

Benötigte Daten für einen Faktorbaum:
- Faktortyp (Parallel/Alternativ/ArrayValue/Intervall)
- Faktorname
- Faktorwertebereich
