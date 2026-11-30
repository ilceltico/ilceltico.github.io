---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: home
---

<style>
/* Intro: text on the left, photo on the right, top edges aligned */
.intro {
    display: grid;
    grid-template-columns: minmax(0, 1fr) 260px;
    gap: 40px;
    align-items: start;
    margin-bottom: 30px;
}
.intro-text > :last-child {
    margin-bottom: 0;
}
.intro-photo {
    margin-top: 8px; /* lines the photo up with the top of "Hello!" */
}
.intro-photo img {
    display: block;
    width: 100%;
    height: auto;
    border-radius: 6px;
}

/* Publications: thumbnail on the left, description on the right */
.split {
    display: block;
    height: 100%;
}
.left {
    float: left;
    margin: 5px 0;
}
.right {
    float: right;
    margin: 5px 0;
}
.small {
    width: 26%;
}
.big {
    width: 68%;
}
/* Every thumbnail in the same 4:3 box, shown whole (never cropped) */
.split.small > div {
    aspect-ratio: 4 / 3;
    display: flex;
    align-items: center;
    justify-content: center;
}
.split.small img,
.split.small video {
    width: 100%;
    height: 100%;
    object-fit: contain;
}

.news-list {
    list-style: none;
    margin: 0 0 16px;
    padding: 0;
}

.news-list li {
    display: grid;
    grid-template-columns: 5.5rem minmax(0, 1fr);
    gap: 0 1.25rem;
    padding: 7px 0;
    line-height: 1.5;
}

.news-list time {
    color: #666;
    font-size: 0.9em;
    font-variant-numeric: tabular-nums;
    white-space: nowrap;
    padding-top: 2px;
}

.news-list .news-text {
    overflow-wrap: anywhere;
}

.news-archive {
    margin-bottom: 28px;
}

.news-archive summary {
    cursor: pointer;
    color: #666;
    font-size: 0.9em;
    margin-bottom: 8px;
}

.news-archive summary:hover {
    color: #111;
}

@media (max-width: 480px) {
    .news-list li {
        grid-template-columns: 4.75rem minmax(0, 1fr);
        column-gap: 0.75rem;
    }
}

/* Phones: stack the photo/text and thumbnail/description columns */
@media (max-width: 600px) {
    .intro {
        grid-template-columns: 1fr;
        gap: 16px;
    }
    /* Photo above the text, small and centred, so the intro shows on the first screen */
    .intro-photo {
        order: -1;
        width: 170px;
        margin: 0 auto;
    }
    .split,
    .split.small,
    .split.big {
        float: none;
        width: 100%;
        height: auto;
        margin: 0 0 12px;
    }
    /* Paper thumbnails: centred, not full-screen */
    .split.small > div {
        max-width: 320px;
        margin: 0 auto;
    }
    .split.big h2 {
        font-size: 1.3rem;
        margin-bottom: 8px;
    }
}

</style>


<div class="intro">
    <div class="intro-text">
    	<h1>Hello!</h1>
        <p>I am Federico, a PhD student at <b><a href="https://www.epfl.ch/"> EPFL</a></b> in Lausanne, Switzerland. I work on 3D Computer Vision in <b><a href="http://cvlab.epfl.ch">EPFL’s CVLab</a></b>, supervised by <b><a href="https://scholar.google.com/citations?user=kzFmAkYAAAAJ&hl=en&oi=ao">Prof. Pascal Fua</a></b>. I work mainly on 3D reconstruction, neural implicit representations (signed and unsigned distance fields, great for tricky surfaces like garments), differentiable meshing, novel view synthesis and Gaussian Splatting.</p>
        <p>In 2025 I spent six months at <b>Meta Reality Labs</b> as a Research Scientist Intern in the Codec Avatars team, working on <a href="https://arxiv.org/abs/2608.23410">photorealistic novel view synthesis of human faces</a>. Back at EPFL, I also supervise students and teach whenever I can, both of which I particularly love!</p>
        <p><b>I'm graduating in 2027 and I'm on the job market</b>, in both industry and academia. Here's my <a href="/assets/CV-FedericoStella.pdf">resume</a>, and feel free to reach out at <a href="mailto:federico.stella95@gmail.com">federico.stella95@gmail.com</a>!</p>
        <p>Apart from research, I love beach tennis (as clear from the pic), bouldering, photography, and I play a bit of music (guitar, drums, sing). If you want to see my research, it's below; if you want to see my pics and music, here's my <a href="https://www.youtube.com/@federicostella95">YouTube</a> and <a href="https://www.instagram.com/ilceltico/">Instagram</a> :)</p>
    </div>
    <div class="intro-photo">
        <img src="/assets/profile.jpg" width="600" height="1071" alt="Federico Stella playing beach tennis" />
    </div>
</div>

<div style="clear: both;"> </div>


# News

<ul class="news-list">
  <li><time datetime="2026-10">Oct 2026</time><div class="news-text"><a href="/papers/2026/s2mdf/">S2MDF</a> and <a href="https://eseiler18.github.io/projects/fcso/">Flow-Corrected Shape Optimization</a> accepted at <strong>NeurIPS</strong>! Also named a <strong>Top Reviewer</strong> (top 8%).</div></li>
  <li><time datetime="2026-08">Aug 2026</time><div class="news-text">New preprint on <a href="https://arxiv.org/abs/2608.23410">photorealistic novel view synthesis of faces</a>, from my Meta internship.</div></li>
  <li><time datetime="2025-12">Dec 2025</time><div class="news-text"><a href="/papers/2025/hrudf/">HRUDF</a> at <strong>NeurIPS</strong>, and received the <strong>EPFL Teaching Excellence Award</strong>.</div></li>
  <li><time datetime="2025-06">Jun 2025</time><div class="news-text">Joined <strong>Meta Reality Labs</strong> as a research intern in the Codec Avatars team.</div></li>
</ul>

<details class="news-archive">
<summary>Older news (2020–2024)</summary>

<ul class="news-list">
  <li><time datetime="2024-10">Oct 2024</time><div class="news-text"><a href="/papers/2024/nsdudf/">Neural Surface Detection</a> at <strong>ECCV</strong>. New preprint on <a href="https://arxiv.org/abs/2410.22422">Gradient Distance Function</a>.</div></li>
  <li><time datetime="2022-12">Dec 2022</time><div class="news-text">Received the <strong>EPFL IC Distinguished Service Award</strong>.</div></li>
  <li><time datetime="2022-10">Oct 2022</time><div class="news-text"><a href="https://bguillard.github.io/meshudf/">MeshUDF</a> at <strong>ECCV</strong>.</div></li>
  <li><time datetime="2021-09">Sep 2021</time><div class="news-text">Started my <strong>PhD at EPFL's CVLab</strong> with Pascal Fua and an <strong>EDIC Fellowship</strong>.</div></li>
  <li><time datetime="2020-12">Dec 2020</time><div class="news-text"><a href="https://github.com/CVLAB-Unibo/compass">Compass</a>, based on my master's thesis, at <strong>NeurIPS (main track)</strong>.</div></li>
  <li><time datetime="2020-03">Mar 2020</time><div class="news-text">Graduated <strong>summa cum laude in Computer Engineering</strong> from the University of Bologna. <a href="https://amslaurea.unibo.it/20197/1/Learning%20a%20Local%20Reference%20Frame%20for%20Point%20Clouds%20using%20Spherical%20CNNs.pdf">Master's thesis</a>.</div></li>
</ul>

</details>

# Publications
*(full list on [scholar](https://scholar.google.com/citations?user=UxEI4sQAAAAJ&hl=en))*

<div style="clear: both;"> </div>

<div>
    <div class="split left small">
        <div>
            <video width="100%" muted autoplay loop playsinline>
                <source src="/assets/s2mdf_thumb.mp4" type="video/mp4">
            </video>
        </div>
    </div>
    <div class="split right big">
    	<h2>S2MDF: A Plug-And-Play Layer for Intersection-Free Multi-Object Signed Distance Fields</h2>
        <p><a class="page-link" href="https://scholar.google.com/citations?user=kpTb5N8AAAAJ&hl=en">Deniz Sayin Mercadier</a>*,
        <a class="page-link" href="https://scholar.google.com/citations?user=UxEI4sQAAAAJ&hl=en">Federico Stella</a>*,
        Aurel Bizeau,
        <a class="page-link" href="https://scholar.google.com/citations?hl=en&user=f2LbcbAAAAAJ">Nicolas Talabot</a>,
        <a class="page-link" href="https://scholar.google.com/citations?user=kzFmAkYAAAAJ&hl=en">Pascal Fua</a>; at NeurIPS 2026 </p>
        <p><b>
            <a href="/papers/2026/s2mdf/">[Project Page]</a>
        	<a href="https://arxiv.org/abs/2605.29761">[Paper]</a>
        	<a href="https://youtu.be/Fm-X_E88Es8">[Video]</a>
        </b></p>
        <p>Objects represented by separate SDFs can interpenetrate. S2MDF is a plug-and-play layer that makes multi-object SDFs intersection-free by construction, during training or as post-processing.</p>
    </div>
</div>

<div style="clear: both;"> </div>

<div>
    <div class="split left small">
        <div>
            <img src="/assets/fcso_thumb.gif" alt="FCSO optimizing a car shape" />
        </div>
    </div>
    <div class="split right big">
    	<h2>Flow-Corrected Shape Optimization: Taming Manifold Drift in High-Dimensional 3D Models</h2>
        <p><a class="page-link" href="https://eseiler18.github.io/">Emilien Seiler</a>,
        <a class="page-link" href="https://scholar.google.com/citations?hl=en&user=f2LbcbAAAAAJ">Nicolas Talabot</a>,
        <a class="page-link" href="https://scholar.google.com/citations?user=T2e15wkAAAAJ&hl=en">Yingxuan You</a>,
        <a class="page-link" href="https://scholar.google.com/citations?user=UxEI4sQAAAAJ&hl=en">Federico Stella</a>,
        <a class="page-link" href="https://scholar.google.com/citations?user=kzFmAkYAAAAJ&hl=en">Pascal Fua</a>; at NeurIPS 2026 </p>
        <p><b>
            <a href="https://eseiler18.github.io/projects/fcso/">[Project Page]</a>
        	<a href="https://arxiv.org/abs/2608.07199">[Paper]</a>
        	<a href="https://github.com/eseiler18/fcso">[Code]</a>
        </b></p>
        <p>Optimizing shapes in the latent space of large 3D generative models makes them drift away from valid shapes. FCSO alternates free gradient steps with a flow-matching correction that brings the shape back onto the manifold.</p>
    </div>
</div>

<div style="clear: both;"> </div>

<div>
    <div class="split left small">
        <div>
            <img id="pp" src="/assets/hrudf_thumb.gif" />
        </div>
    </div>
    <div class="split right big">
    	<h2>High Resolution UDF Meshing via Iterative Networks</h2>
        <p><a class="page-link" href="https://scholar.google.com/citations?user=UxEI4sQAAAAJ&hl=en">Federico Stella</a>,
        <a class="page-link" href="https://scholar.google.com/citations?hl=en&user=f2LbcbAAAAAJ">Nicolas Talabot</a>,
        <a class="page-link" href="https://scholar.google.com/citations?hl=en&user=Bj9g-EEAAAAJ">Hieu Le</a>,
        <a class="page-link" href="https://scholar.google.com/citations?user=kzFmAkYAAAAJ&hl=en">Pascal Fua</a>; at NeurIPS 2025 </p>
        <p><b>
            <a href="/papers/2025/hrudf/">[Project Page]</a>
        	<a href="https://arxiv.org/abs/2509.17212">[Paper]</a>
        	<a href="https://github.com/ilceltico/hrudf">[Code]</a>
        </b></p>
        <p>Meshing neural UDFs at high resolution poses intrinsic challenges, with many algorithms missing entire surface portions. But what if we let an algorithm run multiple times, refining its predictions iteratively?</p>
    </div>
</div>

<div style="clear: both;"> </div>

<div>
    <div class="split left small">
        <div>
            <video width="100%" muted autoplay>
                <source src="/assets/nsdudf_thumb.mp4" type="video/mp4">
            </video>
        </div>
    </div>
    <div class="split right big">
    	<h2>Neural Surface Detection for Unsigned Distance Fields</h2>
        <p><a class="page-link" href="https://scholar.google.com/citations?user=UxEI4sQAAAAJ&hl=en">Federico Stella</a>,
        <a class="page-link" href="https://scholar.google.com/citations?hl=en&user=f2LbcbAAAAAJ">Nicolas Talabot</a>,
        <a class="page-link" href="https://scholar.google.com/citations?hl=en&user=Bj9g-EEAAAAJ">Hieu Le</a>,
        <a class="page-link" href="https://scholar.google.com/citations?user=kzFmAkYAAAAJ&hl=en">Pascal Fua</a>; at ECCV 2024 </p>
        <p><b>
            <a href="/papers/2024/nsdudf/">[Project Page]</a>
        	<a href="https://arxiv.org/abs/2407.18381">[Paper]</a>
        	<a href="https://github.com/ilceltico/nsdudf">[Code]</a>
        </b></p>
        <p>A neural approach to turn a UDF into a local SDF, which can be meshed with traditional algorithms.</p>
    </div>
</div>

<div style="clear: both;"> </div>


<div>
    <div class="split left small">
        <div>
        <video width="100%" muted autoplay loop playsinline>
                <source src="/assets/meshudf_thumb.mp4" type="video/mp4">
            </video>
        </div>
    </div>
    <div class="split right big">
    	<h2>MeshUDF: Fast and Differentiable Meshing of Unsigned Distance Field Networks</h2>
        <p><a href="https://scholar.google.com/citations?user=9c5ruhsAAAAJ&hl=en&oi=ao">Benoit Guillard</a>,
        <a href="https://scholar.google.com/citations?user=UxEI4sQAAAAJ&hl=en&oi=ao">Federico Stella</a>,
        <a href="https://scholar.google.com/citations?user=kzFmAkYAAAAJ&hl=en&oi=ao">Pascal Fua</a>; at ECCV 2022</p>
        <p><b>
        	<a href="https://bguillard.github.io/meshudf/">[Project Page]</a>
        	<a href="https://arxiv.org/abs/2111.14549">[Paper]</a>
        	<a href="https://github.com/cvlab-epfl/MeshUDF">[Code]</a>
        </b></p>
        <p>An extension of Marching Cubes to mesh non-watertight surfaces, applied the output of Unsigned Distance Field networks. We also derive gradients for the reconstructed vertex positions wrt. the UDF field.</p>
    </div>
</div>

<div style="clear: both;"> </div>

<div>
    <div class="split left small">
        <div>
        <img id="pp" src="/assets/compass.png" />
        </div>
    </div>
    <div class="split right big">
    	<h2>Compass: Learning to Orient Surfaces by Self-supervised Spherical CNNs</h2>
        <p><a href="https://scholar.google.com/citations?user=DYADxJAAAAAJ&hl=en&oi=ao">Riccardo Spezialetti</a>,
        <a href="https://scholar.google.com/citations?user=UxEI4sQAAAAJ&hl=en">Federico Stella</a>,
        <a href="https://scholar.google.com/citations?user=JfR9nm0AAAAJ&hl=en&oi=ao">Marlon Marcon</a>,
        <a href="https://scholar.google.com/citations?user=_xB5NUgAAAAJ&hl=en">Luciano Silva</a>,
        <a href="https://scholar.google.com/citations?user=1kcIJG0AAAAJ&hl=en">Samuele Salti</a>,
        <a href="https://scholar.google.com/citations?user=xZVTzyAAAAAJ&hl=en">Luigi Di Stefano</a>; at NeurIPS 2020</p>
        <p><b>
        	<a href="https://arxiv.org/abs/2011.03298">[Paper]</a>
        	<a href="https://github.com/CVLAB-Unibo/compass">[Code]</a>
        </b></p>
        <p>The first end-to-end trained Local Reference Frame for point clouds. It employs Spherical CNNs to extract rotation-invariant features from point clouds, and uses them to locally orient surface patches in a canonical way.</p>
    </div>
</div>

<div style="clear: both;"> </div>