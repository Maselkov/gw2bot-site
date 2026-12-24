<template>
  <main>
    <div class="page-width page-padding">
      <header>
        <h1>GW2Bot Privacy Policy</h1>

        <p>Last Updated: December 25, 2026</p>
      </header>

      <BotDescription />

      <p>We are committed to protecting your&nbsp;privacy. We understand that you do not want the data you provide to GW2Bot to be distributed indiscriminately and this privacy policy explains how we collect data, what we do with it and what controls you have over&nbsp;it. All of the data we acquire from you is collected and processed in accordance with General Data Protection Regulations&nbsp;(GDPR). <strong>We don&rsquo;t sell your data to anyone and we&nbsp;never&nbsp;will.</strong> We don&rsquo;t share it with third parties either, except for the <a href="#combat-logs">combat logs</a> you choose to have&nbsp;processed.</p>

      <p>By using GW2Bot, you consent to the collection of data about your usage of GW2Bot in accordance with this privacy&nbsp;policy. If you use GW2Bot features that require authentication via <dfn><abbr title="Guild Wars 2">GW2</abbr></dfn> access token <em>(hereafter referred to as an&nbsp;&ldquo;<abbr>API</abbr>&nbsp;key&rdquo;),</em> then you also consent to the collection and use of your <abbr>GW2</abbr>&nbsp;gaming data in accordance with this privacy&nbsp;policy. If you do not agree with the use of your data as described in this privacy policy, or the <NuxtLink to="/terms-of-service">Terms of Service</NuxtLink>, please do not use&nbsp;GW2Bot. If you do not agree with the use of your <abbr>GW2</abbr> gaming data as described in this privacy policy, please do not use GW2Bot features that require authentication. <strong>We do not collect any personal data about you such as your name, your age, pictures of your cat, or any other personally identifiable&nbsp;information.</strong></p>

      <p>GW2Bot requires access to Discord message content to enable <ExternalLink href="https://wiki.guildwars2.com/wiki/Chat_link_format"><abbr>GW2</abbr> chat link</ExternalLink> functionality within&nbsp;Discord. This means that GW2Bot can see your messages, but it cannot <em>&ldquo;read&rdquo;</em> or understand your messages; GW2Bot only searches new messages for a&nbsp;valid <abbr>GW2</abbr> chat link and then responds with the appropriate <abbr>GW2</abbr> game element if one is found, otherwise the message is disregarded. The one exception is <a href="#combat-logs">combat log files</a> attached to a&nbsp;message. You can disable chat link previews by using the <code>/server preview_chat_links</code> command. <strong>GW2Bot does not record your message content and never&nbsp;will.</strong></p>

      <p>We reserve the right to change this privacy policy from time to&nbsp;time. If we make any changes to this privacy policy, we will notify you by means of an announcement on the <ExternalLink :href="$supportServerLink">GW2Bot Discord Server</ExternalLink> prior to the changes becoming effective, which will give you the opportunity to review the changes before you choose to continue using&nbsp;GW2Bot. You will also receive a direct message about the changes from GW2Bot when you first interact with GW2Bot after this privacy policy is&nbsp;updated. You can always find a link to this privacy policy in the footer of every page on this website, or by using GW2Bot&rsquo;s <code>/help</code>&nbsp;command.</p>

      <h2 id="what-data-do-we-collect" class="anchor">
        What Data Do We&nbsp;Collect?
      </h2>

      <p>The data collected by GW2Bot depends on the context of your interactions with GW2Bot and the features you&nbsp;use. GW2Bot automatically collects your usage&nbsp;data for analytical and diagnostic purposes when you interact with&nbsp;GW2Bot.</p>

      <p>GW2Bot may also collect and process data that you voluntarily provide, such as your GW2Bot preferences and your <abbr>GW2</abbr> <abbr>API</abbr>&nbsp;key via the&nbsp;<code>/key add</code> command. The data you provide to GW2Bot is securely stored and associated with your Discord User&nbsp;<abbr>ID</abbr> to provide a personalised&nbsp;experience. <a href="#what-are-your-data-protection-rights">Learn more about your data protection&nbsp;rights.</a></p>

      <h3 id="combat-logs" class="anchor">
        Combat Logs
      </h3>

      <p>GW2Bot processes combat logs <em>(<code>.evtc</code>, <code>.zevtc</code> and <code>.zip</code> files)</em> that you upload with the <code>/evtc</code> command, send to GW2Bot in a direct message, or post in a channel where a server admin has turned this feature&nbsp;on. GW2Bot sends these files to <ExternalLink href="https://dps.report/">dps.report</ExternalLink>, a third-party service that creates and hosts the report under its own <ExternalLink href="https://dps.report/privacy">privacy&nbsp;policy</ExternalLink>. The files are uploaded with a dps.report user token, which GW2Bot stores with your Discord User&nbsp;<abbr>ID</abbr>.</p>

      <p>GW2Bot does not keep the files. It stores the report link and a short summary of the fight: the boss, the time, the duration, the result, and the <abbr>GW2</abbr> account names of all players in it. Those players can see the report link when they use the <code>/bosses</code>&nbsp;command. If you don&rsquo;t want real names in the report, use the <code>anonymous</code> option of&nbsp;<code>/evtc</code>.</p>

      <p>If you use a third-party log uploader with your GW2Bot <abbr>EVTC</abbr> <abbr>API</abbr>&nbsp;key, GW2Bot also stores the report links it sends, together with your Discord User&nbsp;<abbr>ID</abbr>.</p>

      <h2 id="how-will-we-use-your-data" class="anchor">
        How Will We Use Your&nbsp;Data?
      </h2>

      <p>GW2Bot may use the information that we collect <em>(subject to your usage of GW2Bot)</em> as described&nbsp;below:</p>

      <ul>
        <li><strong>To improve GW2Bot:</strong> We may use your error logs and general usage data to help in debugging, fixing errors, and making improvements to&nbsp;GW2Bot.</li>

        <li><strong>To provide a personalised experience:</strong> We may use your <abbr>GW2</abbr> <abbr>API</abbr>&nbsp;key to fetch data from <ExternalLink href="https://wiki.guildwars2.com/wiki/API:Main#Authentication">authenticated <abbr>GW2</abbr> <abbr>API</abbr> endpoints</ExternalLink> to provide an experience that is unique and relevant to&nbsp;you. Some examples include searching for an item on your <abbr>GW2</abbr> account, checking your weekly raid progression, and synchronizing your in-game Guild&nbsp;Ranks with Roles in your Discord&nbsp;Server.</li>

        <li><strong>To provide convenience and quality of life&nbsp;features:</strong> We may store your GW2Bot preferences to provide convenience and quality of life features such as sending you opt-in notifications for game events, gem price changes, and other special occurrences such as Daily Mystic&nbsp;Forger.</li>
      </ul>

      <h2 id="data-retention" class="anchor">
        Data Retention
      </h2>

      <p>GW2Bot securely stores <a href="#what-data-do-we-collect">the aforementioned data</a> until it is no longer necessary, or until you request us to erase it &ndash; whichever comes&nbsp;first. This is a case&#8209;by&#8209;case determination that depends on things such as the nature of the data, why it is collected and processed, and relevant legal or operational retention needs.</p>

      <p><strong>When you request us to erase your data, we erase all of your data, and you won&rsquo;t be able to recover this information later.</strong> This does not remove reports hosted by dps.report, which we do not&nbsp;control.</p>

      <h2 id="what-are-your-data-protection-rights" class="anchor">
        What Are Your Data Protection Rights?
      </h2>

      <p>We would like to make sure you are fully aware of all of your data protection rights. Every user is entitled to the&nbsp;following:</p>

      <ul>
        <li><strong>The right to access:</strong> You have the right to request copies of your&nbsp;data.</li>

        <li><strong>The right to rectification:</strong> You have the right to request that we correct any information you believe is inaccurate. You also have the right to request that we complete any information you believe is&nbsp;incomplete.</li>

        <li><strong>The right to erasure:</strong> You have the right to request that we erase your&nbsp;data.</li>

        <li><strong>The right to restrict processing:</strong> You have the right to request that GW2Bot restrict the processing of your data, under certain conditions.</li>

        <li><strong>The right to object to processing:</strong> You have the right to object to GW2Bot processing your data, under certain conditions.</li>

        <li><strong>The right to data portability:</strong> You have the right to request that we transfer the data that we have collected to another organization, or directly to you, under certain conditions.</li>
      </ul>

      <p>If you make a request, we have one month to respond to you. If you would like to exercise any of these rights, please contact us via the <ExternalLink :href="$supportServerLink">GW2Bot Discord&nbsp;Server</ExternalLink>.</p>
    </div>
  </main>
</template>

<script>
import BotDescription from '@/components/bot-description.vue'
import metadata from '@/assets/js/metadata'

export default defineNuxtComponent({
  name: 'PrivacyPolicyPage',
  components: {
    BotDescription
  },
  head () {
    return metadata({
      title: 'Privacy Policy | GW2Bot',
      description: 'GW2Bot privacy policy'
    })
  }
})
</script>

<style lang="scss" scoped>
h2.anchor {
  margin-top: -$nav-height;
  padding-top: $nav-height + $h2-margin-px;
}

h3.anchor {
  scroll-margin-top: $nav-height;
}

p, li {
  position: relative;
  z-index: 1;
}
</style>
