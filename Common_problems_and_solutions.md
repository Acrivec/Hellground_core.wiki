# Common problems and solutions

## <span id="DBC_Files"> DBC Files </span>

### <span id="I_want_to_open_a_.2A.dbc_file_to_view_its_content._How_should_I_do_that.3F"> I want to open a \*.dbc file to view its content. How should I do that? </span>

DBC files can be viewed using DBCTool, available from core repository [(Link here)](http://tbc-core.hellground.net/core/downloads). Each file content is a simple table. To get the description of columns check [*DBCStructure.h*](https://bitbucket.org/_hellground/hellground-core/src/default/src/game/DBCStructure.h).

If you want to view contents of [Spell.dbc](Spell "Spell.dbc") there is an easier way. Just check out the dbc_spell table in world database, which can be useful. It is just a copy of [Spell.dbc](Spell "Spell.dbc") with properly named columns, which helps a lot.

### <span id="I_want_to_edit_a_.2A.dbc_file._How_can_I_do_that.3F"> I want to edit a \*.dbc file. How can I do that? </span>

You should not. We don't modify DBC files, they are built-in into clients and editing them can have unpredictable consequences. On the other hand, sometimes we need to change something set-up by DBC data, in 99% of cases these are spells, we do modify spell data server-side to hack some mechanics. That is because we don't know the exact spell mechanics. Spell-specific data are modified in [*SpellMgr*](https://bitbucket.org/_hellground/hellground-core/src/default/src/game/SpellMgr.cpp)::LoadSpellCustomAttr(). And always remember: such modifications must be done very cautiously.
