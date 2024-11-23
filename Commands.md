[Source code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/commands/)

# Command List:

<table>
  <tr>
    <th align=center>
      <div>Parameters</div>
      <div><sub><code>&lt;&gt;</code> - required</sub></div>
      <div><sub><code>[]</code> - optional</sub></div>
    </th>
    <th>Description</th>
    <th>Permissions (Default)</th>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms help</code></h3>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td align=center>
      <code>[command]</code>
    </td>
    <td>Displays command help or the list of existing commands.</td>
    <td align=center>
      <div><code>magicspells.command.help</code> (Everyone)</div>
    </td>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms reload</code></h3>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td align=center>
      <code>[player]</code>
    </td>
    <td>Reloads MagicSpells. If a player is specified, then it reloads their spellbook.</td>
    <td align=center>
      <div><code>magicspells.command.reload</code> (OP)</div>
      <div><code>magicspells.command.reload.spellbook</code> (OP)</div>
    </td>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms reloadeffectlib</code></h3>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td></td>
    <td>Reloads EffectLib, the shaded version inside MagicSpells.</td>
    <td align=center>
      <div><code>magicspells.command.reload.effectlib</code> (OP)</div>
    </td>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms taskinfo</code></h3>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td></td>
    <td>Displays information about how many MagicSpells and EffectLib Bukkit tasks are active. This is helpful for monitoring performance.</td>
    <td align=center>
      <div><code>magicspells.command.taskinfo</code> (OP)</div>
    </td>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms resetcd</code></h3>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td align=center>
      <code>[player] [spell]</code>
    </td>
    <td>
      <div>Reset cooldown:</div>
      <ul>
        <li><code>player</code> can be <code>*</code> to refer to all online players.</li>
        <li><code>spell</code> can be <code>*</code> to refer to all spells.</li>
      </ul>
    </td>
    <td align=center>
      <div><code>magicspells.command.resetcd</code> (OP)</div>
    </td>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms mana show</code></h3>
      <div>Alias: <code>/mana</code></div>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td></td>
    <td>Display your mana.</td>
    <td align=center>
      <div><code>magicspells.command.mana.show</code> (OP)</div>
    </td>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms mana reset</code></h3>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td align=center>
      <code>[player]</code>
    </td>
    <td>Reset mana of yourself or another player.</td>
    <td align=center>
      <div><code>magicspells.command.mana.reset</code> (OP)</div>
    </td>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms mana setmax</code></h3>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td align=center>
      <code>[player] &lt;amount&gt;</code>
    </td>
    <td>Set the max mana of yourself or another player.</td>
    <td align=center>
      <div><code>magicspells.command.mana.setmax</code> (OP)</div>
    </td>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms mana add</code></h3>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td align=center>
      <code>[player] &lt;amount&gt;</code>
    </td>
    <td>Add mana to yourself or another player.</td>
    <td align=center>
      <div><code>magicspells.command.mana.add</code> (OP)</div>
    </td>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms mana set</code></h3>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td align=center>
      <code>[player] &lt;amount&gt;</code>
    </td>
    <td>Set your or another player's mana to a new value.</td>
    <td align=center>
      <div><code>magicspells.command.mana.set</code> (OP)</div>
    </td>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms mana updaterank</code></h3>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td align=center>
      <code>[player]</code>
    </td>
    <td>Update your or another player's mana rank.</td>
    <td align=center>
      <div><code>magicspells.command.mana.updaterank</code> (OP)</div>
    </td>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms variable show</code></h3>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td align=center>
      <code>&lt;variable&gt; [player]</code>
    </td>
    <td>Display value of a variable.</td>
    <td align=center>
      <div><code>magicspells.command.variable.show</code> (OP)</div>
    </td>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms variable modify</code></h3>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td align=center>
      <code>&lt;variable&gt; &lt;player&gt; &lt;varMod&gt;</code>
    </td>
    <td>Modify a variable's value.</td>
    <td align=center>
      <div><code>magicspells.command.variable.modify</code> (OP)</div>
    </td>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms magicitem</code></h3>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td align=center>
      <code>&lt;magicItem&gt; [amount] [player]</code>
    </td>
    <td>Give a user a Magic Item.</td>
    <td align=center>
      <div><code>magicspells.command.magicitem</code> (OP)</div>
    </td>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms util download</code></h3>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td align=center>
      <code>&lt;url&gt; &lt;fileName&gt;</code>
    </td>
    <td>Download a file from the specified URL and save it with the specified name.</td>
    <td align=center>
      <div><code>magicspells.command.util.download</code> (OP)</div>
    </td>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms util update</code></h3>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td align=center>
      <code>&lt;url&gt; &lt;fileName&gt;</code>
    </td>
    <td>This behaves the same as the download command, except it can overwrite existing files.</td>
    <td align=center>
      <div><code>magicspells.command.util.update</code> (OP)</div>
    </td>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms util saveskin</code></h3>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td align=center>
      <code>[player]</code>
    </td>
    <td>Save a player's current skin data to a readable file.</td>
    <td align=center>
      <div><code>magicspells.command.util.saveskin</code> (OP)</div>
    </td>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms util listgoals</code></h3>
      <div><b>Since <code>4.0 Beta 14</code></b></div>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td align=center>
      <code>[uuid]</code>
    </td>
    <td>List a Mob's goals.</td>
    <td align=center>
      <div><code>magicspells.command.util.listgoals</code> (OP)</div>
    </td>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms profilereport</code></h3>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td></td>
    <td>Save profile report to a file.</td>
    <td align=center>
      <div><code>magicspells.command.profilereport</code> (OP)</div>
    </td>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms debug</code></h3>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td align=center>
      <code>[level]</code>
    </td>
    <td>Toggle MagicSpells debug mode. Optionally provide a debug level.</td>
    <td align=center>
      <div><code>magicspells.command.debug</code> (OP)</div>
    </td>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms magicxp</code></h3>
      <div>Alias: <code>/magicxp</code></div>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td></td>
    <td>Display your MagicXp.</td>
    <td align=center>
      <div><code>magicspells.command.magicxp</code> (OP)</div>
    </td>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms cast self</code></h3>
      <div>Aliases: <code>/cast</code> & <code>/c</code></div>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td align=center>
      <code>&lt;spell&gt; [-p:<a href="#power-parameter">[power]</a>] [spellArgs]</code>
    </td>
    <td>Cast a spell.</td>
    <td align=center>
      <div><code>magicspells.command.cast.self</code> (Everyone)</div>
      <div><code>magicspells.command.cast.self.helper</code> (OP) - to be able to cast helper spells</div>
    </td>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms cast as</code></h3>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td align=center>
      <code>&lt;player/UUID&gt; &lt;spell&gt; [-p:<a href="#power-parameter">[power]</a>] [spellArgs]</code>
    </td>
    <td>Force a player to cast a spell.</td>
    <td align=center>
      <div><code>magicspells.command.cast.as</code> (OP)</div>
    </td>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms cast on</code></h3>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td align=center>
      <div><b>Before <code>4.0 Beta 14</code>:</b></div>
      <div><code>&lt;player/UUID&gt; &lt;spell&gt;</code></div>
      <br/>
      <div><b>Since <code>4.0 Beta 14</code>:</b></div>
      <div><code>&lt;player/UUID&gt; &lt;spell&gt; [-p:<a href="#power-parameter">[power]</a>] [spellArgs]</code></div>
    </td>
    <td>Cast a spell on an entity.</td>
    <td align=center>
      <div><code>magicspells.command.cast.on</code> (OP)</div>
    </td>
  </tr>
  <!-- command -->
  <tr>
    <th colspan=3>
      <h3><code>/ms cast at</code></h3>
    </th>
  </tr>
  <!-- data -->
  <tr>
    <td align=center>
      <code>&lt;spell&gt; &lt;world&gt; &lt;x&gt; &lt;y&gt; &lt;z&gt; [pitch] [yaw]</code>
    </td>
    <td>Cast a spell at a location.</td>
    <td align=center>
      <div><code>magicspells.command.cast.at</code> (OP)</div>
    </td>
  </tr>
</table>



# Power parameter:

- With this parameter you can define spell power: `-p:1.0`
- Access to the power parameter can be toggled using the `magicspells.command.cast.power` permission.



---
<!--suppress HtmlDeprecatedAttribute -->
<div align="center">
    <h2><i>Magic without writing Java</i></h2>
    <h6><i>This is just some padding so that the header linking experience is better.</i></h6>
    <br>
    <img src="https://files.jasperlorelai.eu/magicspells/images/readme_icon.png" alt="MagicSpells Icon">
    <hr>
</div>
