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
        <h1 class="ian">Ian Dardik</h1>
    </div>

    <div class="wrapper">
        <img src="assets/images/ian_dardik_cmu.jpg" width="200" class="float-left"/>
        <div class="side-panel">
            <p>
                I am a Software Engineering Ph.D. student at Carnegie Mellon University.
                My research uses compositional techniques to scale formal verification and other formal analyses to complex systems, especially distributed systems.
            </p>
            <ul class="social-media-list">
                <li>
                    <!--<a class="u-email" href="mailto:idardik (at) andrew (dot) cmu (dot) edu">idardik (at) andrew (dot) cmu (dot) edu</a>-->
                    Email: idardik (at) andrew (dot) cmu (dot) edu
                </li>
                <li>
                    <a href="https://scholar.google.com/citations?user=UOf7BfgAAAAJ&hl=en">Google Scholar</a>
                </li>
                <li>
                    <a href="https://www.linkedin.com/in/ian-dardik-a96054139/">
                        <span class="username">LinkedIn</span>
                    </a>
                    &#8226;
                    <a href="https://github.com/iandardik">
                        <span class="username">GitHub</span>
                    </a>
                </li>
                <!--
                <li>
                    <a href="https://github.com/iandardik">
                        <svg class="svg-icon"><use xlink:href="/assets/minima-social-icons.svg#github"></use></svg>
                        <span class="username">iandardik</span>
                    </a>
                </li>
                <li>
                    <a href="https://www.twitter.com/IanDardik">
                        <svg class="svg-icon"><use xlink:href="/assets/minima-social-icons.svg#twitter"></use></svg>
                        <span class="username">IanDardik</span>
                    </a>
                </li>
                -->
            </ul>
        </div>
    </div>

    <div class="wrapper pub-list sect">
        <h2>Publications</h2>
        <ul>
            <li>
                <a href="assets/papers/Compositional_Inductive_Invariants_preprint.pdf"><h4>Compositional Inductive Invariant Inference via Assume-Guarantee Reasoning</h4></a>
                <p>
                    <b>Ian Dardik</b> and Eunsuk Kang <br/>
                    <i>Under submission</i>
                </p>
            </li>
            <li>
                <a href="https://etaps.org/2027/conferences/tacas/"><h4>Behavioral Robustness of Control Systems Under ω-Regular Specifications</h4></a>
                <p>
                    Krishnendu Chatterjee, <b>Ian Dardik</b>, Eunsuk Kang, Satya Prakash Nayak <br/>
                    <i>TACAS 2027</i> (to appear)
                </p>
            </li>
            <li>
                <a href="https://etaps.org/2027/conferences/ifs/"><h4>Automated Identification of Unsafe Control Actions in STPA</h4></a>
                <p>
                    <b>Ian Dardik</b>, Yining She, Sam Procter, Keaton Hanna, Lutz Wrage, Eunsuk Kang <br/>
                    <i>iFS 2027</i> (to appear)
                </p>
            </li>
            <li>
                <a href="assets/papers/constrained_ltl_icse25.pdf"><h4>Constrained LTL Specification Learning from Examples</h4></a>
                <p>
                    Changjian Zhang, Parv Kapoor, <b>Ian Dardik</b>, Leyi Cui, Romulo Meira-Goes, David Garlan, Eunsuk Kang <br/>
                    <i>ICSE 2025</i>
                </p>
            </li>
            <li>
                <a href="assets/papers/recomp_fmcad24.pdf"><h4>Recomposition: A New Technique for Efficient Compositional Verification</h4></a>
                <p>
                    <b>Ian Dardik</b>, April Porter, Eunsuk Kang <br/>
                    <i>FMCAD 2024</i>
                </p>
            </li>
            <li>
                <a href="assets/papers/fortis_fmcad23.pdf"><h4>Fortis: A Tool for Analysis and Repair of Robust Software Systems</h4></a>
                <p>
                    Changjian Zhang, <b>Ian Dardik</b>, Rômulo Meira-Góes, David Garlan, Eunsuk Kang. <br/>
                    <i>FMCAD 2023</i> (Tool paper)
                </p>
            </li>
            <li>
                <a href="assets/papers/safe_env_cav23.pdf"><h4>Safe Environmental Envelopes of Discrete Systems</h4></a>
                <p>
                    Rômulo Meira-Góes, <b>Ian Dardik</b>, Eunsuk Kang, Stéphane Lafortune, Stavros Tripakis. <br/>
                    <i>CAV 2023</i>
                </p>
            </li>
            <li>
                <a href="assets/papers/ind_inf_fmcad22.pdf"><h4>Plain and Simple Inductive Invariant Inference for Distributed Protocols in TLA+</h4></a>
                <p>
                    William Schultz, <b>Ian Dardik</b>, Stavros Tripakis. <br/>
                    <i>FMCAD 2022</i>
                </p>
            </li>
            <li>
                <a href="assets/papers/verif_cpp22.pdf"><h4>Formal Verification of a Distributed Dynamic Reconfiguration Protocol</h4></a>
                <p>
                    William Schultz, <b>Ian Dardik</b>, Stavros Tripakis. <br/>
                    <i>CPP 2022</i>
                </p>
            </li>
            <li>
                <a href="assets/papers/design_opodis21.pdf"><h4>Design and Analysis of a Logless Dynamic Reconfiguration Protocol</h4></a>
                <p>
                    William Schultz, Siyuan Zhou, <b>Ian Dardik</b>, Stavros Tripakis. <br/>
                    <i>OPODIS 2021</i>
                </p>
            </li>
        </ul>
    </div>

    <div class="wrapper pub-list sect">
        <h2>Talks</h2>
        <ul>
            <li>
                <a href="https://2026.mwpls.org/"><h4>Compositional Inductive Invariant Inference for Component-Based Parameterized Systems</h4></a>
                <p>
                    <i>Midwest Programming Languages Summit, November 2026</i> (Iowa City, IA, USA)
                </p>
            </li>
            <li>
                <a href=""><h4>Compositional Inductive Invariant Inference via Assume-Guarantee Reasoning</h4></a>
                <p>
                    <i>Khoury Talks @ Northeastern University, October 2026</i> (Boston, MA, USA)
                </p>
            </li>
            <li>
                <a href="https://fmcad.org/FMCAD25/student_forum/"><h4>Towards Fully Automated Compositional Inductive Invariant Inference</h4></a>
                <p>
                    <i>FMCAD 2025 Student Forum</i> (Menlo Park, CA, USA)
                </p>
            </li>
            <li>
                <a href="https://zoom.us/rec/play/SAHHk_50TUYcRYwbFIRkLnxaQc1x49AS4tmaxsBOVEOZ9UDcgv1-88Ty8LTkImFizqVPynMa08V5SbKp.XbjdXtkBgTGUsxOP?eagerLoadZvaPages=&accessLevel=meeting&canPlayFromShare=true&from=share_recording_detail&continueMode=true&componentName=rec-play&originRequestUrl=https%3A%2F%2Fzoom.us%2Frec%2Fshare%2F9R-v3UE0vu-pdQOkWqDomjaw5PbkktrHqEns9Zx6CKXhVTy-ZKcwfjc6oKm6vcYt.Kq_kJro6yxLwHmeQ">
                    <h4>Fully Compositional Inductive Invariant Inference in TLA+</h4>
                </a>
                <i>TLA+ Foundation Presentation, September 2025</i> (Online) <br/>
                <a href="https://discuss.tlapl.us/msg06490.html"><h5>Event Notification</h5></a>
            </li>
            <li>
                <a href="https://fmcad.org/FMCAD24/program/"><h4>Recomposition: A New Technique for Efficient Compositional Verification</h4></a>
                <p>
                    <i>FMCAD 2024</i> (Prague, Czech Republic)
                </p>
                <img src="assets/images/talk_fmcad24.jpg" height="320px" />
            </li>
            <li>
                <br />
                <a href="http://www.i-cav.org/2023/program/"><h4>Safe Environmental Envelopes of Discrete Systems</h4></a>
                <p>
                    <i>CAV 2023</i> (Paris, France)
                </p>
                <img src="assets/images/talk_cav23.jpg" height="320px" />
            </li>
        </ul>
    </div>

    <div class="wrapper pub-list sect">
        <h2>Awards and Media</h2>
        <ul>
            <li>
                Highlight in the <a href="https://foundation.tlapl.us/blog/2025-06-dev-update/index.html">TLA+ Blog</a> for our research <a href="https://foundation.tlapl.us/grants/grant-recipients/index.html">funded by a TLA+ Foundation grant.</a>
            </li>
            <li>
                Mention in the <a href="https://international.tau.ac.il/cmu-tau-joint-school">news article</a> for the 2023 <a href="https://cmu-tau-specs.github.io/">SPECS Summer School</a>.
            </li>
            <li>
                Participated in the <a href="https://fm.csl.sri.com/SSFT22/">SRI International 2022 Summer School</a>.
            </li>
            <li>
                Recipient of Northeastern's 2022 Khoury College Graudate Research Award (<a href="https://www.khoury.northeastern.edu/meet-the-2022-khoury-college-award-winners/#ian">News Article</a>).
            </li>
        </ul>
    </div>

    <div class="wrapper sect">
        <h2>Service</h2>
        <p>
            Artifact Evaluation PC:
            <a href="https://etaps.org/2027/conferences/tacas/">TACAS'27</a>,
            <a href="https://esweek.org/emsoft-artifact-evaluation-committee/">EMSOFT'26</a>,
            <a href="https://etaps.org/2026/conferences/tacas/">TACAS'26</a>
        </p>
        <p>
            Posters and Demos PC:
            <a href="https://iccps.acm.org/2025/wip-abstracts/index.html">ICCPS'25</a>
        </p>
        <p>
            Co-chair for CMU's <a href="https://s3d.cmu.edu/events/sssg.html">SSSG</a> Software Research Seminar (2024-2026)
        </p>
    </div>

    <div class="wrapper sect">
        <h2>Bio</h2>
        <p>At Carnegie Mellon, I am advised by Professor <a href="https://eskang.github.io/">Eunsuk Kang</a> and a member of <a href="https://cmu-soda.github.io/">SoDA Lab</a>.</p>
        <p>Prior to joining CMU, I was a Masters student at Northeastern University in the <a href="https://www.khoury.northeastern.edu/information-for-overview/current-masters-and-certificate-students/khoury-research-apprenticeship/past-participants/">Khoury Research Apprenticeship Program</a>, supervised by Professor <a href="http://www.ccs.neu.edu/~stavros/">Stavros Tripakis</a>.</p>
    </div>
  </body>
</html>
