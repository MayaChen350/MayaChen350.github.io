<script>
    import { Content } from "../../../lib/menu";
    import ContentMenu from "../../../lib/sections/ContentMenu.svelte";
</script>

<ContentMenu contentType={Content.TensionHigh} />
<section>
    <main>
        <h2>About</h2>

        <p>
            <em>Tension High</em> is yet another video game project that contrasts
            its quirkiness with psychological horror. You play a very outgoing and
            and erratic girl called Élodie who's now stuck into survival in a high
            school with another thousand students. There are 13-14 characters in
            the main cast, all with their own unique traits and personality.
        </p>

        <p>
            You might find some similarities with games like Persona 4,
            Danganronpa or even Undertale as they've all left an impression on
            me before I got the idea for that story. However, I do try to put a
            lot of my personal touch in this work, which if you know me
            personally, might make a lot of sense when you see it.
        </p>
        <p>
            I do like to make fun of/exaggerate on the clichés or reused ideas I
            take, sometimes just to bring things to a certain point, which can
            make my work intentionally corny. It's also corny in general, you
            might quickly stop wondering if it is on purpose or not. May you
            enjoy this respite, as I may show myself quite cruel and punishing
            to my readers at time.
        </p>

        <h2>Status</h2>

        <p>
            I am still writing and rewriting Tension High while you're reading
            all this, well if I have the time for it that is. Tension High is a
            side-project going on since around February 2025, and while I still
            struggle to choose the directions for both my game and characters,
            I'm surprised and glad of how far it went in such a short time. It
            did start as a joke in the end but I'd be more than happy to publish
            if not just one chapter of Tension High one day.
        </p>
        <p>
            I have kept the same list of character since the very beginning (my
            ideas did change overtime though) and have been slowly making each
            of them in their proper characters. I also write some short stories,
            experiments and ideas down. I like to make a lot of that work public
            for anyone to read, and a lot of it can be found in this <a
                target="_blank"
                href="https://drive.google.com/drive/u/1/folders/1DgaYsdC6DQjlaI5DjpHmy1edKqHwZ_3k"
                >google drive folder.</a
            > Right now, everything there is just text files, but I might add other
            types of work here later too.
        </p>
        <p>
            To solve the absence of visuals Tension High currently have, I have
            been learning and practicing visual arts together with my work on
            Tension High. The one I stuck with so far is pixel art, which I have
            always been in love with anyway. It's not easy but I at least seem
            to be learning a tiny bit faster than my hand was learning to draw
            anything correctly... Which means if things go okay I might finally
            come out with some personally drawn concept arts for my characters
            soon!
        </p>
        <p>
            For the soundtrack, even though I am pretty far from the point of
            benefiting from one right now, if I'm not ending up my father's
            daughter and pick up music myself I'll probably ask... Well, my father, if hopefully he has the time for it. I already listen to his music sometimes when I work on Tension High, and a lot of his work already has the type of vibe I'd want for my game to have, so asking him feels kind of an obvious choice. Making is music is more of a hobby to him though, but well so is Tension High to me. I recommend his <a href="https://music.youtube.com/playlist?list=OLAK5uy_kw50Lgc2tI5MjSe6TYnsbX2pRVj8KGpps&si=L-6bjISxHHnMcmYd&drli=1" target="_blank">2020 work</a> and of course, <a href="https://music.youtube.com/playlist?list=OLAK5uy_ltnxm4gWmvB4w-PbHa7cs1uGZB0RQN-MI&si=8Xg4SitqiOlIUj_b&drli=1" target="_blank">The Amigara Enigma</a> which he published in 2024 to understand what I'm talking about. Also, after playing Mortis Ghost's OFF, its original soundtrack by Alias Conrad Coldwood cannot convince me more of how a more experimental soundtrack could be awesome for a project like this.
            <!-- <p> --
            <!--     <em>Tension High</em> is a <strong>character-driven</strong> game -->
            <!--     where your worst enemy is <em><strong>yourself.</strong></em> -->
            <!-- </p> -->
            <!-- <p> -->
            <!--     When war finally breaks out in your country, in an attempt to reduce -->
            <!--     casualties, the peaceful village you grew up in is forced to do what -->
            <!--     it has always done best: <em>Staying invisible.</em> -->
            <!-- </p> -->
            <!-- <p> -->
            <!--     Your high school, which fate has chosen other plans for, is spared. -->
            <!--     Due to the conditions outside, -->
            <!--     <strong>leaving is <em>no longer</em> an option.</strong> -->
            <!--     In a situation like this, yourself and others realise it fast enough: -->
            <!--     <strong>You are <em>trapped.</em> </strong> -->
            <!-- </p> -->
            <!---->
            <!-- <p> -->
            <!--     In the events that will follow, you will meet a handful of unique -->
            <!--     people for who, just like you, the future seems dim and uncertain. When -->
            <!--     the <em><strong>tension</strong></em> -->
            <!--     rises, some -->
            <!--     <strong>show who they are</strong>, while others, -->
            <!--     <strong><em>lose</em> it entirely.<strong></strong></strong> -->
            <!-- </p> -->
        </p>
    </main>
</section>

<style>
    @import url("https://fonts.googleapis.com/css2?family=Jersey+10+Charted&family=Special+Elite&display=swap");

    section {
        font-size: 1.75rem;
        color: ghostwhite;
        padding: 0 2rem;

        h2 {
            font-size: 4rem;
            font-weight: bold;
            letter-spacing: 1.5px;
            text-decoration: underline;
            padding-bottom: 0.5rem;
        }

        strong {
            color: salmon;
            font-weight: bold;
        }

        em {
            font-size: 2.2rem;
            font-weight: bold;
        }

        p {
            font-family: "Special Elite", system-ui;
            line-height: 2.9rem;
            padding-bottom: 2.5rem;
        }

        a {
            color: lightsteelblue;
            text-decoration: underline;
        }
    }
</style>
