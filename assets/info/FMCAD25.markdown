---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: default
footer: null
---
<html>
  <head>
    <meta charset="utf-8">
    <title>{{ page.title }}</title>
    <link rel="stylesheet" href="/assets/styles/mystyle.css"/>
  </head>
  <body>
    <div class="wrapper">
        <h1>Towards Fully Automated Compositional Inductive Invariant Inference</h1>
        <p>
            <b>Authors:</b> <a href="https://iandardik.github.io/">Ian Dardik</a> and <a href="https://eskang.github.io/">Eunsuk Kang</a>
        </p>
        <p>
            <b>Abstract.</b>
            Inductive invariants are formulas that are important for verification, yet are complex and difficult to infer.
            In this work, we observe that inductive invariant formulas are complex primarily because they must be closed under the transition relation of an entire system.
            Therefore, we propose a new approach in which we (Step 1) decompose a system into components, (Step 2) assign an assume-guarantee contract to each component, and (Step 3) prove that each component fulfills its contract by inferring a <i>local inductive invariant</i>.
            The key advantage to local inductive invariant inference is that a local invariant need only be closed under the transition relation for its component, which is simpler than the transition relation for the entire system.
            Once local invariant inference is complete, system-wide safety follows by construction because the conjunction of all local invariants becomes an inductive invariant for the entire system.
            <br/>
            We use our prior work on <a href="https://iandardik.github.io/assets/papers/recomp_fmcad24.pdf">Recomposition</a> to automate Step 1 and leverage existing off-the-shelf inductive invariant inference tools to automate Step 3.
            In particular, we use the <a href="https://github.com/will62794/endive">Endive</a> tool for local invariant inference in our case studies.
            We are currently building an <i>assumption inference</i> tool called <a href="https://github.com/cmu-soda/carini">Carini</a> to automate Step 2.
            <br/>
            We have applied our framework to several case studies which provide evidence that local invariants can be inferred more efficiently than global invariants.
            Our case studies also show that local inductive invariants provide modular insights about a specification that are not offered by global invariants.
        </p>

        <p>
            Here are some helpful links:
            <ul>
                <li>
                    Our <a href="https://iandardik.github.io/assets/papers/Compositional_Inductive_Invariants_preprint.pdf">paper</a> (preprint) on the theory of compositional inductive invariants.
                </li>
                <li>
                    <a href="https://github.com/cmu-soda/carini">Carini</a>, our automated assumption inference tool that automates Step (2) (contract inference) of our framework.
                </li>
                <li>
                    A <a href="https://zoom.us/rec/play/YYs4KG3pR00dYwqoZhrs8NDrgOl7SR-_PQf-S9V3zY1y6wFatSp3jMaJh0KrdOYiJ14b9LkPKO_wWQKa.u99I8NUVgcQNYngM?eagerLoadZvaPages=sidemenu.billing.plan_management&accessLevel=meeting&canPlayFromShare=true&from=share_recording_detail&continueMode=true&componentName=rec-play&originRequestUrl=https%3A%2F%2Fzoom.us%2Frec%2Fshare%2F9R-v3UE0vu-pdQOkWqDomjaw5PbkktrHqEns9Zx6CKXhVTy-ZKcwfjc6oKm6vcYt.Kq_kJro6yxLwHmeQ">video recording</a> of Ian's talk to the TLA+ Foundation about compositional inductive invariant inference and our efforts to automate it.
                </li>
                <li>
                    <a href="https://iandardik.github.io/">Ian Dardik's website</a>
                </li>
                <li>
                    <a href="https://eskang.github.io/">Eunsuk Kang's website</a>
                </li>
            </ul>
        </p>

        <p>
            Our research is supported by a grant from the <a href="https://foundation.tlapl.us/index.html">TLA+ Foundation</a>.
        </p>
    </div>
  </body>
</html>
