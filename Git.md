**Beginning of work with repository.**  

<p>Step 1: Creating local repository on the machine.</p>

<pre>
<code>
echo "# <Name>" >> README.md
git init
git add README.md
git commit -m "first commit"
git remote add origin https://github.com/DawidSarnecki/<Name>.git
git push -u origin master
</code>
</pre>

<p>Step 2: Commiting our changes.</p>

<pre>
<code>
git add .
git commit -m "GIT first steps"
git push origin [my-branch]
</code>
</pre>  
***

**Cloning the existing repository**  
<pre>
<code>
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY
</code>
</pre>
***

**Pushing an existing repository from the command line**  
<pre>
<code>
git remote add origin https://github.com/DawidSarnecki/Notes.git
git push -u origin [my-branch]
</code>
</pre>
***

**Undo changes after "git add" and before "commit"**  
<pre>
<code>
git reset [myFilePath.txt]
</code>
</pre>
_After execute this command I can delete this pointered file from source._