### How to:
- Open Chrome and go to your twitter profile (https://twitter.com/USERNAME/with_replies)
- Open Chrome Developer Console.
- Type 'allow pasting' and hit enter
- Copy and Paste the code below into the console

```
const SELECTORS = {
  TWEET: '[data-testid="tweet"]',
  CARET: '[data-testid="caret"]',
  MENU_ITEM: '[role="menuitem"]',
  CONFIRM_SHEET_CONFIRM: '[data-testid="confirmationSheetConfirm"]',
  UNRETWEET_CONFIRM: '[data-testid="unretweetConfirm"]',
  UNRETWEET: '[data-testid="unretweet"]',
  RETWEET_BTN: '[data-testid="retweet"], [data-testid="unretweet"]',
  TOAST: '[data-testid="toast"]'
};

const DELAY_TIMES = {
  SHORT: 500,
  BETWEEN_MIN: 4000,              // random wait between deletions: 4–7 s
  BETWEEN_MAX: 7000,
  SCROLL: 3000,
  BACKOFF_START: 15 * 60 * 1000,  // first rate-limit pause: 15 min
  BACKOFF_MAX: 60 * 60 * 1000,    // longest pause: 60 min
  BATCH_PAUSE: 15 * 60 * 1000     // planned pause after each batch
};

const BATCH_SIZE = 150;             // take a break after this many deletions
const KEEP_IF_RETWEETS_OVER = 20;   // keep your tweets with MORE than this many reposts
const KEEP_MY_RETWEETS = false;     // true = also keep your retweets of popular tweets
const DRY_RUN = false;              // true = only log what would happen, delete nothing
const MAX_EMPTY_SCROLLS = 8;        // stop after this many scrolls with nothing new

const deleteAllTweets = async () => {
  const processedButtons = new Set();
  const delay = (ms) => new Promise(resolve => setTimeout(resolve, ms));
  const randomDelay = () =>
    delay(DELAY_TIMES.BETWEEN_MIN + Math.random() * (DELAY_TIMES.BETWEEN_MAX - DELAY_TIMES.BETWEEN_MIN));
  const closeMenu = () =>
    document.dispatchEvent(new KeyboardEvent('keydown', { key: 'Escape', bubbles: true }));
  const minutes = (ms) => Math.round(ms / 60000);

  const waitFor = async (selector, timeout = 2000) => {
    const start = Date.now();
    while (Date.now() - start < timeout) {
      const el = document.querySelector(selector);
      if (el) return el;
      await delay(100);
    }
    return null;
  };

  const isRateLimited = () => {
    const toast = document.querySelector(SELECTORS.TOAST);
    return !!toast && /too many|rate|limit|wrong|try again/i.test(toast.textContent);
  };

  // Did the tweet actually go away? Wait up to 3 s for it to leave the page
  const wasRemoved = async (tweet, button) => {
    for (let i = 0; i < 30; i++) {
      if (!tweet.isConnected) return true;
      if (button.isConnected === false) return true;
      if (isRateLimited()) return false;
      await delay(100);
    }
    return !tweet.isConnected;
  };

  const getRetweetCount = (tweet) => {
    const btn = tweet.querySelector(SELECTORS.RETWEET_BTN);
    if (!btn) return 0;
    const label = btn.getAttribute('aria-label') || '';
    const exact = label.match(/([\d,]+)\s+repost/i);
    if (exact) return parseInt(exact[1].replace(/,/g, ''), 10);
    const m = btn.textContent.trim().match(/([\d.]+)\s*([KM]?)/i);
    if (!m) return 0;
    const n = parseFloat(m[1]);
    const unit = m[2].toUpperCase();
    return Math.round(unit === 'K' ? n * 1e3 : unit === 'M' ? n * 1e6 : n);
  };

  const getDeleteButtons = () =>
    Array.from(document.querySelectorAll(`${SELECTORS.TWEET} ${SELECTORS.CARET}`));

  let deleted = 0;
  let kept = 0;
  let emptyScrolls = 0;
  let backoff = DELAY_TIMES.BACKOFF_START;

  const handleRateLimit = async (button) => {
    closeMenu();
    processedButtons.delete(button);   // retry this tweet later
    console.warn(`Too many requests — pausing ${minutes(backoff)} min (removed so far: ${deleted})`);
    await delay(backoff);
    backoff = Math.min(backoff * 2, DELAY_TIMES.BACKOFF_MAX);
  };

  while (emptyScrolls < MAX_EMPTY_SCROLLS) {
    const deleteButtons = getDeleteButtons().filter(b => !processedButtons.has(b));

    if (deleteButtons.length === 0) {
      window.scrollBy(0, 2000);
      await delay(DELAY_TIMES.SCROLL);
      emptyScrolls++;
      continue;
    }
    emptyScrolls = 0;

    for (const button of deleteButtons) {
      try {
        processedButtons.add(button);

        const tweet = button.closest(SELECTORS.TWEET);
        if (!tweet || !tweet.isConnected) continue;

        const isMyRetweet = !!tweet.querySelector(SELECTORS.UNRETWEET);
        const rtCount = getRetweetCount(tweet);
        const filterApplies = !isMyRetweet || KEEP_MY_RETWEETS;

        if (filterApplies && rtCount > KEEP_IF_RETWEETS_OVER) {
          kept++;
          console.log(`Keeping (${rtCount} reposts) — kept so far: ${kept}`);
          continue;
        }

        if (DRY_RUN) {
          console.log(`[DRY RUN] Would remove ${isMyRetweet ? 'retweet' : 'tweet'} (${rtCount} reposts)`);
          continue;
        }

        button.scrollIntoView({ block: 'center' });
        button.click();
        await delay(DELAY_TIMES.SHORT);

        const menuItems = Array.from(document.querySelectorAll(SELECTORS.MENU_ITEM));
        const deleteOption = menuItems.find(item => item.textContent.trim() === 'Delete');
        let success = false;
        let attempted = false;

        if (deleteOption) {
          attempted = true;
          deleteOption.click();
          const confirm = await waitFor(SELECTORS.CONFIRM_SHEET_CONFIRM);
          if (confirm) {
            confirm.click();
            success = await wasRemoved(tweet, button);
          }
        } else {
          closeMenu();
          await delay(DELAY_TIMES.SHORT);
          const unretweetButton = tweet.querySelector(SELECTORS.UNRETWEET);
          if (unretweetButton) {
            attempted = true;
            unretweetButton.click();
            const confirm = await waitFor(SELECTORS.UNRETWEET_CONFIRM);
            if (confirm) {
              confirm.click();
              await delay(1500);
              success = !tweet.querySelector(SELECTORS.UNRETWEET) && !isRateLimited();
            }
          }
        }

        if (!attempted) continue;

        if (!success || isRateLimited()) {
          await handleRateLimit(button);
          break;   // re-scan the page after the pause
        }

        deleted++;
        backoff = DELAY_TIMES.BACKOFF_START;   // reset after a success
        console.log(`Removed ${deleted}`);

        if (deleted % BATCH_SIZE === 0) {
          console.log(`Batch of ${BATCH_SIZE} done — resting ${minutes(DELAY_TIMES.BATCH_PAUSE)} min`);
          await delay(DELAY_TIMES.BATCH_PAUSE);
        }

        await randomDelay();
      } catch (error) {
        console.error('An error occurred:', error);
        closeMenu();
      }
    }
  }

  console.log(`Done. Removed: ${deleted}, kept: ${kept}`);
};

deleteAllTweets();
