<p>Unoficial port from Fabric of <a href="https://www.curseforge.com/linkout?remoteUrl=https%253a%252f%252fmodrinth.com%252fmod%252fbig-water">Big Water</a> to NeoForge. </p>

<p>Tired of looking at the same 16x16 water or lava texture repeated for every single block with no differences? Yearning for a little less Moiré?</p>

<p><strong>Big Water</strong> changes things up, bringing more small-scale variation with large-scale textures! Resource packs can provide fluid textures at double, triple, quadruple size and beyond, then define how many blocks they should cover. You can also change the scale to your heart's content via the config screen, even if no compatible packs are active!</p>

<p><img src="https://cdn.modrinth.com/data/8DnPmuty/images/be54bc524991c41d887829621240e5c951c64982.gif" alt="Comparison between BigWater lava and vanilla lava">  </p>

<p>Included in the mod are 3 sample packs:</p>

<ul>
<li>Vanilla. As close to vanilla as I could make it but with a more varied texture covering 4x4 blocks</li>
<li>Rekindled. Similar to <a href="https://www.curseforge.com/linkout?remoteUrl=https%253a%252f%252fmodrinth.com%252fresourcepack%252ffire-rekindled">Fire Rekindled</a>. Also scaled to 4x4 blocks.</li>
<li>Stylized. Similar to <a href="https://www.curseforge.com/linkout?remoteUrl=https%253a%252f%252fmodrinth.com%252fresourcepack%252fstylized-liquids">Stylized Liquids</a>. Also scaled to 4x4 blocks  </li>
</ul>

<p>All of these also include animated normal maps for any shaders that support it.</p>

<p>And yes, I know that diagonally flowing textures are far from perfect. If you're a developer feel free to check out the code, I would appreciate suggestions for handling those better.</p>

<h2><em>For resource pack creators:</em></h2>

<p>Put your bigger textures in <code>assets/bigwater/textures/block/</code>, then include a file like this:</p>

<p><code>assets/bigwater/config/bigwater.json</code></p>

<pre><code>{&#10;   &quot;textureScale&quot;:{&#10;      &quot;minecraft:water&quot;:4,&#10;      &quot;minecraft:lava&quot;:4&#10;   }&#10;}</code></pre>

<p>If the mod doesn't find any custom textures in the folder above it will use the ones in the <code>minecraft/textures/block</code> folder instead.</p>

<p>Disclaimers:</p>

<ul>
<li>While the scale can be set for each fluid independently, it applies to both still and flowing textures.</li>
<li>Normal and specular textures work as expected, but POM will run into the same issues as repeat CTM on blocks, i.e. seams on every block.</li>
</ul>
