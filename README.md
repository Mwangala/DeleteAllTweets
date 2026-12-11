S/O to ChatGPT for helping optimize the code LOL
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
  SHORT: 400,
  LONG: 2500,
  SCROLL: 3000,
  RATE_LIMIT: 5 * 60 * 1000   // 5 min backoff
};

const KEEP_IF_RETWEETS_OVER = 20;   // keep your tweets with MORE than this many reposts
const KEEP_MY_RETWEETS = false;     // true = also keep your retweets of popular tweets
const DRY_RUN = false;              // true = only log what would happen, delete nothing
const MAX_EMPTY_SCROLLS = 8;        // stop after this many scrolls with nothing new

const deleteAllTweets = async () => {
  const processedButtons = new Set();
  const delay = (ms) => new Promise(resolve => setTimeout(resolve, ms));
  const closeMenu = () =>
    document.dispatchEvent(new KeyboardEvent('keydown', { key: 'Escape', bubbles: true }));

  // Wait for an element to appear instead of assuming it's there
  const waitFor = async (selector, timeout = 2000) => {
    const start = Date.now();
    while (Date.now() - start < timeout) {
      const el = document.querySelector(selector);
      if (el) return el;
      await delay(100);
    }
    return null;
  };

  // Read a tweet's repost count; returns 0 if it can't be found
  const getRetweetCount = (tweet) => {
    const btn = tweet.querySelector(SELECTORS.RETWEET_BTN);
    if (!btn) return 0;

    // Exact number from the accessibility label, e.g. "1234 reposts. Repost"
    const label = btn.getAttribute('aria-label') || '';
    const exact = label.match(/([\d,]+)\s+repost/i);
    if (exact) return parseInt(exact[1].replace(/,/g, ''), 10);

    // Fallback: visible text, e.g. "1.2K"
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

  while (emptyScrolls < MAX_EMPTY_SCROLLS) {
    const deleteButtons = getDeleteButtons().filter(b => !processedButtons.has(b));

    // Scroll to load more instead of quitting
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
        if (!tweet) continue;

        const isMyRetweet = !!tweet.querySelector(SELECTORS.UNRETWEET);
        const rtCount = getRetweetCount(tweet);
        const filterApplies = !isMyRetweet || KEEP_MY_RETWEETS;

        // Skip popular tweets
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

        if (deleteOption) {
          deleteOption.click();
          const confirm = await waitFor(SELECTORS.CONFIRM_SHEET_CONFIRM);
          if (confirm) {
            confirm.click();
            deleted++;
            console.log(`Deleted ${deleted}`);
          }
          await delay(DELAY_TIMES.LONG);
        } else {
          // Not your tweet: close the menu so it doesn't block the next click
          closeMenu();
          await delay(DELAY_TIMES.SHORT);

          const unretweetButton = tweet.querySelector(SELECTORS.UNRETWEET);
          if (unretweetButton) {
            unretweetButton.click();
            const confirm = await waitFor(SELECTORS.UNRETWEET_CONFIRM);
            if (confirm) {
              confirm.click();
              deleted++;
              console.log(`Unretweeted ${deleted}`);
            }
            await delay(DELAY_TIMES.LONG);
          }
        }

        // Back off when X shows an error toast
        const toast = document.querySelector(SELECTORS.TOAST);
        if (toast && /wrong|limit|try again/i.test(toast.textContent)) {
          console.warn('Rate limited — pausing 5 minutes');
          await delay(DELAY_TIMES.RATE_LIMIT);
        }
      } catch (error) {
        console.error('An error occurred:', error);
        closeMenu();
      }
    }
  }

  console.log(`Done. Removed: ${deleted}, kept: ${kept}`);
};

deleteAllTweets();
