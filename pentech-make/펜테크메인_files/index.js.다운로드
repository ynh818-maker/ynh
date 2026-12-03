/* ================================ [COMMON] ================================ */
const animationMap = new WeakMap();
let counters = [];

let secondLastPathSegment = location.href.split('/')[location.href.split('/').length - 2],
    parameter = new URLSearchParams(window.location.search),
    varUA = navigator.userAgent.toLowerCase(),
    userLang = navigator.language || navigator.userLanguage;

let html = document.querySelector("html"),
    body = document.querySelector("body"),
    main = document.querySelector("main"),
    section = document.querySelectorAll("section"),
    header = document.querySelector("#header"),
    footer = document.querySelector("#footer"),
    menuicon = document.querySelector("#menuicon"),
    gnb = document.querySelector("#gnb"),
    drawer = document.querySelector("#drawer"),
    cursor = document.querySelector('#cursor');

let scrollTop = window.scrollY;
lastScroll = 0,
    responsiveWidth = 1024,
    mouseX = 0,
    mouseY = 0,
    cursorX = 0,
    cursorY = 0,
    lastHeight = window.innerHeight,
    maxHeight = getMaxHeightSubMenu(header);

let lenisUse = true,
    scrollReset = false;

let lenis;


/* ================================ [AOS & LENIS INIT] ================================ */

AOS.init({
    duration: 1000,
});

if (lenisUse === true) {
    lenis = new Lenis({
        duration: 1.5,
        easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)),
    });

    function raf(time) {
        lenis.raf(time);
        requestAnimationFrame(raf);
    }

    requestAnimationFrame(raf);

    // lenis.destroy();
}


/* ================================ [WINDOW EVENT] ================================ */

window.addEventListener("scroll", function () {
    scrollTop = Math.max(window.scrollY, 0);
    if (header.classList.contains("hover") || header.classList.contains("on") || menuicon.classList.contains("active")) {
        return false;
    }

    if (scrollTop > lastScroll && scrollTop > header.offsetHeight) {
        header.classList.remove("active");
    } else {
        header.classList.add("active");
    }

    if (scrollTop > header.offsetHeight) {
        header.classList.add("bg");
    } else {
        header.classList.remove("bg");
    }

    if (window.innerHeight !== lastHeight) {
        lastHeight = window.innerHeight;
    }

    lastScroll = scrollTop;
});

window.addEventListener("resize", function () {
    if (window.innerHeight !== lastHeight) {
        lastHeight = window.innerHeight;
    }
    maxHeight = getMaxHeightSubMenu(header);

    header.querySelectorAll("#gnb>li>.sub_menu>ul").forEach(function (el) {
        el.style.height = maxHeight;
    });

    header.querySelector(".header_bg").style.height = maxHeight;
});

window.addEventListener("load", function () {
    DOMContentLoadedRefresh(0);

    if (scrollReset === true) {
        if ('scrollRestoration' in history) {
            history.scrollRestoration = 'manual';
        }
    }
});

window.addEventListener("DOMContentLoaded", function () {
    /* ================================ <header> ================================ */
    if (doesElementExist("#menuicon")) {
        menuicon.addEventListener("click", function () {
            this.classList.toggle("active");
        });
    }

    if (doesElementExist("#header")) {
        header.querySelectorAll("#gnb>li>a").forEach(function (el) {
            el.parentElement.addEventListener("mouseenter", function () {
                if (window.innerWidth > responsiveWidth) {
                    header.classList.add("hover");
                }
            });
        });

        header.querySelectorAll("#gnb>li>.sub_menu>ul").forEach(function (el) {
            el.style.height = maxHeight;
        });

        header.querySelector(".header_bg").style.height = maxHeight;

        header.querySelectorAll("#gnb,.header_bg").forEach(function (el) {
            el.addEventListener("mouseleave", function (e) {
                if (window.innerWidth > responsiveWidth) {
                    header.classList.remove("hover");
                }
            });
        });

    }

    /* ================================ <drawer> ================================ */
    if (doesElementExist("#drawer")) {
        drawer.querySelectorAll(".gnb>li>a").forEach(function (el) {
            el.addEventListener("click", function (e) {
                let li = this.parentElement,
                    sub_menu = this.nextElementSibling;
                if (sub_menu) {
                    e.preventDefault();
                    drawer.querySelectorAll('.gnb li.active .sub_menu').forEach(function (active_sub_menu) {
                        if (sub_menu != active_sub_menu) {
                            active_sub_menu.parentElement.classList.remove("active");
                            slideUp(active_sub_menu, .4);
                        }
                    });
                    if (li.classList.contains("active")) {
                        slideUp(sub_menu, .4);
                        li.classList.remove("active");
                    } else {
                        slideDown(sub_menu, .4);
                        li.classList.add("active");
                    }
                }
            });
        });
    }

    /* ================================ <family_site> ================================ */
    if (doesElementExist("#family_site")) {
        footer.querySelector("#family_site").addEventListener("change", function (e) {
            window.open(this.value)
        });
    }

    /* ================================ <cursor> ================================ */
    if (doesElementExist("#cursor")) {
        window.addEventListener('mousemove', updateCursor);
        animateCursor();
    }

    /* ================================ <main> ================================ */
    if (doesElementExist("#main_page")) {
        var s01_swiper = new Swiper(".s01 .swiper", {
            effect: "fade",
            fadeEffect: {
                crossFade: true,
            },
            loop: true,
            autoplay: {
                delay: 8000,
                disableOnInteraction: false,
            },
            on: {
                init: function (swiper) {
                    swiper.slides.forEach(function (slide, slideIndex) {
                        let pagination = slide.querySelector(".pagination");
                        pagination.innerHTML = "";

                        for (let i = 0; i < swiper.slides.length; i++) {
                            pagination.innerHTML += `<span class="${i == slideIndex ? "active" : ""}"></span>`;
                        }

                        slide.querySelectorAll(".pagination span").forEach(function (span, spanIndex) {
                            span.addEventListener("click", function (e) {
                                if (swiper.params.loop) {
                                    swiper.slideToLoop(spanIndex);
                                } else {
                                    swiper.slideTo(spanIndex);
                                }
                            });
                        });

                        slide.querySelector(".prev").addEventListener("click", function () {
                            swiper.slidePrev();
                        });
                        slide.querySelector(".next").addEventListener("click", function () {
                            swiper.slideNext();
                        });
                    });
                },
            }
        });

        let original = document.querySelector('.s02 .left_wrap .title_wrap');
        let target = document.querySelector('.s02 .center_wrap');

        if (original && target) {
            let clone = original.cloneNode(true);
            clone.classList.remove('original');
            clone.classList.add('clone');
            target.appendChild(clone);
        }


        /* ===============================
        s03 : Swiper + ScrollTrigger
        =============================== */

        let s03_swiper_slide = null;
        let s03_swiper_tab = null;
        let s03ST = null;
        let isPC = window.innerWidth >= 768;

        /* ---------- Swiper ---------- */

        function initS03Swiper() {

            // tab swiper
            s03_swiper_tab = new Swiper(".s03 .left_wrap .swiper", {
                direction: 'vertical',
                spaceBetween: 15,
                slidesPerView: "auto",
                watchSlidesProgress: true,
            });

            // content swiper
            s03_swiper_slide = new Swiper(".s03 .right_wrap .swiper", {
                speed: 500,
                slidesPerView: 1,
                autoHeight: true,
                centeredSlides: true,
                watchSlidesProgress: true,
                direction: window.innerWidth >= 768 ? 'vertical' : 'horizontal',
                spaceBetween: window.innerWidth >= 768 ? 60 : 30,
                allowTouchMove: window.innerWidth < 768,
            });
        }

        function killS03Swiper() {
            if (s03_swiper_slide) {
                s03_swiper_slide.destroy(true, true);
                s03_swiper_slide = null;
            }
            if (s03_swiper_tab) {
                s03_swiper_tab.destroy(true, true);
                s03_swiper_tab = null;
            }
        }

        /* ---------- ScrollTrigger ---------- */

        function initS03Scroll() {
            const section = document.querySelector(".s03");
            if (!section || !s03_swiper_slide) return;

            const slideCount = s03_swiper_slide.slides.length;

            s03ST = ScrollTrigger.create({
                trigger: section,
                start: "top top",
                end: () => `+=${window.innerHeight / 1.5 * slideCount}`,
                pin: true,
                scrub: 0.5,
                onUpdate(self) {
                    const index = Math.min(
                        slideCount - 1,
                        Math.round(self.progress * (slideCount - 1))
                    );

                    if (s03_swiper_slide.activeIndex !== index) {
                        s03_swiper_slide.slideTo(index);
                    }

                    s03_swiper_tab.slides.forEach((slide, i) => {
                        slide.classList.toggle("active", i === index);
                    });
                }
            });

            // tab click → scroll
            s03_swiper_tab.slides.forEach((slide, index) => {
                slide._s03Click = (e) => {
                    e.preventDefault();

                    // 즉시 UI 반영
                    s03_swiper_slide.slideTo(index);
                    s03_swiper_tab.slides.forEach((s, i) => {
                        s.classList.toggle("active", i === index);
                    });

                    // scroll 이동
                    const targetScroll =
                        s03ST.start +
                        (s03ST.end - s03ST.start) * (index / (slideCount - 1));

                    gsap.to(window, {
                        scrollTo: targetScroll,
                        duration: 0.25,
                        ease: "power1.out"
                    });
                };

                slide.addEventListener("click", slide._s03Click);
            });
        }

        function killS03Scroll() {
            if (s03ST) {
                s03ST.kill();
                s03ST = null;
            }

            if (s03_swiper_tab) {
                s03_swiper_tab.slides.forEach(slide => {
                    if (slide._s03Click) {
                        slide.removeEventListener("click", slide._s03Click);
                        delete slide._s03Click;
                    }
                });
            }
        }

        /* ---------- Setup ---------- */

        function setupS03() {
            killS03Scroll();
            killS03Swiper();

            initS03Swiper();

            if (window.innerWidth >= 768) {
                initS03Scroll();
            }
        }

        /* ---------- Init & Resize ---------- */

        setupS03();

        window.addEventListener("resize", () => {
            const nowPC = window.innerWidth >= 768;

            if (nowPC !== isPC) {
                isPC = nowPC;
                setupS03();
            }
        });


        let s04_swiper = new Swiper(".s04 .content_wrap .content .swiper", {
            spaceBetween: 20,
            slidesPerView: 1,
            speed: 400,
            navigation: {
                prevEl: ".s04 .swiper_controls .button.prev",
                nextEl: ".s04 .swiper_controls .button.next",
            },
            pagination: {
                el: ".s04 .swiper_controls .pagination_wrap .swiper-progressbar",
                type: "progressbar",
            },
            autoplay: {
                delay: 5000,
                disableOnInteraction: false,
            },
            on: {
                init(swiper) {
                    const wrap = swiper.el.closest(".s04");
                    const currentEl = wrap.querySelector(".pagination_wrap .current");
                    const totalEl = wrap.querySelector(".pagination_wrap .total");

                    const total = swiper.slides.length;
                    currentEl.textContent = 1;
                    totalEl.textContent = total;
                },
                slideChange(swiper) {
                    const wrap = swiper.el.closest(".s04");
                    const currentEl = wrap.querySelector(".pagination_wrap .current");

                    currentEl.textContent = swiper.realIndex + 1;
                }
            }
        });

        if(doesElementExist(".main_form")){
            const selectEl = document.querySelector('select');
            selectEl.addEventListener('change', function() {
                this.classList.add("active");
            });
        }

    }

    if(doesElementExist(".tab_wrap")){
        let liner_loop_slider = new Swiper(".tab_wrap .swiper",{
            slidesPerView: "auto",
            spaceBetween: 10,
            on:{
                init: function (swiper) {
                    const activeIndex = [...swiper.slides].findIndex(slide =>
                        slide.classList.contains("active")
                    );

                    if (activeIndex > -1) {
                        swiper.slideTo(activeIndex, 0);
                    }
                }
            }
        });
    }

    if(doesElementExist(".liner_loop_slider")){
        let liner_loop_slider = new Swiper(".liner_loop_slider",{
            slidesPerView: "auto",
            spaceBetween: 40,
            speed: 14000,
            centeredSlides: true,
            allowTouchMove: false,
            autoplay:{
                delay: 0,
                disableOnInteraction: false,
            },
            on:{
                init:function(swiper){
                    swiper.slideTo(2,0);
                }
            }
        });
    }

    /* ================================ <sub> ================================ */
    if (doesElementExist("#sub_page")) {
        if(doesElementExist("#sub_page.history")){
           const tabLinks = document.querySelectorAll('.tab li');
            const sections = document.querySelectorAll('.history_wrap .group');

            tabLinks.forEach((el, index) => {
                el.querySelector("a").addEventListener('click', (e) => {
                    e.preventDefault();
                    const target = sections[index];
                    if (!target) return;

                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });

                    // 클릭 시 바로 active 적용
                    tabLinks.forEach(link => link.classList.remove('active'));
                    el.classList.add('active');
                });
            });

            // 스크롤 시 active 업데이트
            window.addEventListener('scroll', () => {
                let currentIndex = 0;

                sections.forEach((section, index) => {
                    const top = section.getBoundingClientRect().top;
                    if (top <= window.innerHeight / 2) {
                        currentIndex = index;
                    }
                });

                tabLinks.forEach(link => link.classList.remove('active'));
                tabLinks[currentIndex].classList.add('active');
            });
        }
        
        if(doesElementExist("#sub_page.technology.list_page")){
            if(doesElementExist(".example .swiper")){
                let example_slider = new Swiper(".example .swiper",{
                    breakpoints:{
                        0: {
                            slidesPerView: 1.5,
                            spaceBetween: 15,
                        },
                        451:{
                            slidesPerView: 2,
                            spaceBetween: 20,
                        },
                        768:{
                            slidesPerView: 2.5,
                            spaceBetween: 20,
                        },
                        1025:{
                            slidesPerView: 3,
                            spaceBetween: 20,
                        },
                        1321:{
                            slidesPerView: 3.5,
                            spaceBetween: 20,
                        },
                    },
                });
            }

            if(doesElementExist(".example .splide")){
                const listSplide = new Splide('.example .splide', {
                    type: 'loop',
                    focus: 'center',
                    drag: "free",
                    pagination: false,
                    arrows: false,
                    autoWidth: true,
                    gap: '20px',
                    autoScroll: {
                        speed: 0.5,
                    },
                });

                listSplide.mount(window.splide.Extensions);
            }
        }
        if(doesElementExist("#sub_page.faq")){
            let faq_list = document.querySelector(".faq_list");
            faq_list.querySelectorAll(".faq_title").forEach(function (el) {
                el.addEventListener("click", function (e) {
                    let li = this.parentElement,
                        sub_menu = this.nextElementSibling;
                    if (sub_menu) {
                        e.preventDefault();
                        faq_list.querySelectorAll('.faq_desc').forEach(function (active_sub_menu) {
                            if (sub_menu != active_sub_menu) {
                                active_sub_menu.parentElement.classList.remove("active");
                                slideUp(active_sub_menu, .4);
                            }
                        });
                        if (li.classList.contains("active")) {
                            slideUp(sub_menu, .4);
                            li.classList.remove("active");
                        } else {
                            slideDown(sub_menu, .4);
                            li.classList.add("active");
                        }
                    }
                });
            });
        }
        if(doesElementExist("#sub_page.example.list_gallery")){
            document.querySelectorAll(".content_wrap .right_wrap>ul>li").forEach(function(el){
                // el.querySelector(".img_wrap img").setAttribute("src",getYouTubeThumbnail(el.querySelector("a").href));
            });
        }
    }


    /* ================================ <inquiry> ================================ */
    if (doesElementExist(".inquiry_form")) {
        let button_submit = document.querySelector(".inquiry_form button[type='submit']"),
            form = document.querySelector(".inquiry_form"),
            f_name = document.querySelector(".f_name"),
            f_company = document.querySelector(".f_company"),
            f_tel = document.querySelector(".f_tel"),
            f_email = document.querySelector(".f_email"),
            f_content = document.querySelector(".f_content"),
            f_privacy = document.querySelector(".f_privacy"),
            f_file = document.querySelectorAll(".f_file"),
            file_name = document.querySelectorAll(".file_name");

        let submit_message = "",
            submit_error_message = "";

        /* Form Submit False */
        form.addEventListener('submit', function (event) {
            event.preventDefault();
        });

        /* Download */
        if (f_file[0]) {
            const default_text = document.querySelectorAll(".file_name")[0].textContent;
            f_file.forEach((el, index) => {
                el.addEventListener("change", () => {
                    const file = el.files[0];
                    if (!file) return false;

                    const fileSize = file.size;
                    const fileName = file.name;
                    const maxMB = 1000;
                    let max_boolean = false;
                    let displaySize = '';
                    if (fileSize >= 1024 ** 2) {
                        const sizeInMB = (fileSize / (1024 ** 2)).toFixed(2);
                        displaySize = `${sizeInMB} MB`;

                        if (parseFloat(sizeInMB) > maxMB) {
                            if (location.href.includes("/kor/")) {
                                alert(`"${fileName}" 파일의 용량이 ${maxMB}MB를 초과했습니다.`);
                            } else {
                                alert(`"${fileName}" file size exceeds ${maxMB}MB.`);
                            }
                            file_name[index].innerHTML = `<span title="${default_text}">${default_text}</span>`;
                            max_boolean = true;
                        }
                    } else if (fileSize >= 1024) {
                        const sizeInKB = (fileSize / 1024).toFixed(2);
                        displaySize = `${sizeInKB} KB`;
                    } else {
                        displaySize = `${fileSize} Bytes`;
                    }

                    if (max_boolean == false) {
                        file_name[index].innerHTML = `
                            <span title="${displaySize}">${fileName}</span>
                        `;
                    }
                });
            });
        }


        if (f_tel) {
            f_tel.setAttribute("maxlegth", "11")
            f_tel.addEventListener("input", function (e) {
                autoHyphen(this)
            })
        }

        /* Submit */
        button_submit.addEventListener("click", (e) => {
            e.preventDefault();
            if (!validateInput(f_name, "text", f_name.getAttribute("placeholder"))) {
                return false;
            }
            if (!validateInput(f_company, "text", f_company.getAttribute("placeholder"))) {
                return false;
            }
            if (!validateInput(f_tel, "num", f_tel.getAttribute("placeholder"), f_tel.getAttribute("placeholderCheck"))) {
                return false;
            }
            if (!validateInput(f_email, "email", f_email.getAttribute("placeholder"), f_email.getAttribute("placeholderCheck"))) {
                return false;
            }
            if (!validateInput(f_content, "text", f_content.getAttribute("placeholder"))) {
                return false;
            }
            if (location.href.includes("/kor/")) {
                submit_message = "제출하기";
                submit_error_message = "전송에 실패했습니다.";
                if (!validateInput(f_privacy, "checkbox", "개인 정보 수집에 동의해 주세요.")) {
                    return false;
                }
                if (!confirm("문의내용을 전송하시겠습니까?")) {
                    return false;
                }
            } else if (location.href.includes("/eng/")) {
                submit_message = "Submit";
                submit_error_message = "Failed to submit.";

                if (!validateInput(f_privacy, "checkbox", "Consent to the collection and use of personal information is required.")) {
                    return false;
                }
                if (!confirm("Would you like to submit your inquiry?")) {
                    return false;
                }
            }

            formData = new FormData(form);
            formData.append('mode', 'contact');

            $.ajax({
                url: '../../api/contact/contact.php',
                type: 'POST',
                data: formData,
                contentType: false,
                processData: false,
                success(res) {
                    console.log(res);
                    if (res.rst) {
                        form.reset();
                        alert(res.msg);
                        button_submit.disabled = false;
                        button_submit.textContent = submit_message;
                    } else {
                        alert(res.msg || info.alertError);
                        button_submit.disabled = false;
                        button_submit.textContent = submit_message;
                    }
                },
                error(err) {
                    console.error('AJAX Error:', err);
                    alert(submit_error_message);
                    button_submit.disabled = false;
                    button_submit.textContent = submit_message;
                }
            });
        });
    }

    DOMContentLoadedRefresh(0);
});

function getMaxHeightSubMenu(header) {
    let maxHeight = 0;

    const lists = header.querySelectorAll("#gnb > li > .sub_menu > ul");

    // ⭐ 측정 전에 초기화
    lists.forEach(el => {
        el.style.height = 'auto';
    });

    lists.forEach(el => {
        const height = el.scrollHeight;
        if (height > maxHeight) {
            maxHeight = height;
        }
    });

    return maxHeight + "px";
}
