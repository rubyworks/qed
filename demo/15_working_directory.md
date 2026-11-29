# Working Directory

Demonstrations are run in a temporary directory, `tmp/qed` in the project,
so that the files they make are kept out of the way.

    File.basename(Dir.pwd).assert == 'qed'

Let's make a few files there, one of them hidden and one in a directory
of its own.

    require 'fileutils'

    File.write('example.txt', 'An example.')
    File.write('.hidden', 'Hidden.')

    FileUtils.mkdir_p('sub/dir')
    File.write('sub/dir/deep.txt', 'Deep.')

The directory is cleared before a session starts. To clear it at other
times, say before each demonstration, there is the `clear_working_directory!`
helper.

    clear_working_directory!

Everything in it is gone,

    Dir.children('.').assert == []

and the directory itself remains, with us still in it.

    File.assert.directory?(Dir.pwd)

It is usually called from an applique file, like so:

    Before :demo do
      clear_working_directory!
    end

When demonstrations are run from the project's root instead, with the
`--rooted` option, there is no temporary directory, and the helper raises
an error in place of clearing the project.
