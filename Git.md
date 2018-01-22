**Beginning of work with repository.**  
1.step
<pre>
<code>
echo "# <name>" >> README.md
git init
git add README.md
git commit -m "first commit"
git remote add origin https://github.com/DawidSarnecki/<Name>.git
git push -u origin master
</code>
</pre>

2.step
<pre>
<code>
git add .
git commit -m "GIT first steps"
git push origin <your-branch>
</code>
</pre>
***
**Cloning a repository**  
</pre>
<code>
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY
</code>
</pre>
***
**Pushing an existing repository from the command line**  
<pre>
<code>
git remote add origin https://github.com/DawidSarnecki/Notes.git
git push -u origin master
</code>
</pre>
***
**Undo changes after "git add" and before "commit"**  
<code>
git reset <file_name.test>  
</code>
_After execute this command I can delete this pointered file from source._


