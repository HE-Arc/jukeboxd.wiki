```mermaid
gantt
    title Planning Réel du Projet
    dateFormat YYYY-MM-DD
    axisFormat %d/%m

    Direction Artistique, maquettes & logos (main)     :done, da, 2026-09-28, 1d
    Init projet Laravel (main)                         :done, laravel, 2026-10-08, 1d
    #3 feat-3/models            :done, f3, 2026-10-21, 2026-10-22
    #5 feat-5/spotify-auth         :done, f5, 2026-10-22, 1d
    #6 feat-6/register-auth         :done, f6, 2026-10-22, 2026-10-28
    #7 feat-7/layout               :done, f7, 2026-10-28, 1d
    #13 feat-13/star              :done, f13, 2026-10-28, 2026-11-02
    rendu-inter - Seeders & persistance des notes      :done, ri, 2026-10-28, 2026-11-02
    Rendu intermédiaire (PR #27)                       :milestone, m1, 2026-11-02, 0d

    #9 feat-9/spotify-search     :done, f9, 2026-11-09, 1d
    #12 feat-12/listened             :done, f12, 2026-11-09, 2026-11-26
    #19 feat-19/full-list      :done, f19, 2026-11-26, 1d
    #14 feat-14/favorite-albums        :done, f14, 2026-11-26, 1d
    #10 feat-10/caching              :done, f10, 2026-11-30, 1d
    #11 feat-11/details-view      :done, f11, 2026-11-30, 1d

    #8 feat-8/user-profile      :done, f8, 2026-12-07, 1d
    #20 feat-20/darkmode      :done, f20, 2026-12-07, 1d
    #23 feat-23/accessibility   :done, f23, 2026-12-07, 1d

```