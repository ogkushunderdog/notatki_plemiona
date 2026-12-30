Hermitowskie Notatki edited by Mago



Zmiana w notatkowanie.js
Dodałem flagę suppress_auto_next: przy zmianie właściciela notatka dalej się czyści (jak wcześniej), komunikat zostaje, ale po zapisie nie ma przejścia do kolejnego raportu — zostajesz na tym samym, możesz ręcznie iść dalej po swojej liście.


if (NotesScript.village_info.player_id !== village_player_id) {
    NotesScript.suppress_auto_next = true;
    NotesScript.add_note('');
    throw 'Docelowa wioska zmieni\u{142}a w\u{142}a\u{15B}ciciela';
}
