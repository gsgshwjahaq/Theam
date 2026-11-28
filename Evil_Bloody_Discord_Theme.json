const TIME_ZONE = 'America/Chicago';

let originalDateTimeFormat;
let dateLocaleMethods;
let installed = false;

export function start() {
    if (installed) return;
    installed = true;

    try {
        originalDateTimeFormat = Intl.DateTimeFormat;

        Intl.DateTimeFormat = new Proxy(originalDateTimeFormat, {
            construct(target, args, newTarget) {
                const options = args[1] ?? {};

                if (options.timeZone) {
                    return Reflect.construct(target, args, newTarget);
                }

                const nextArgs = [
                    args[0],
                    { ...options, timeZone: TIME_ZONE }
                ];

                return Reflect.construct(target, nextArgs, newTarget);
            }
        });
    } catch (error) {
        logger.error('Could not override Intl.DateTimeFormat', error);
    }

    try {
        dateLocaleMethods = {
            toLocaleString: Date.prototype.toLocaleString,
            toLocaleDateString: Date.prototype.toLocaleDateString,
            toLocaleTimeString: Date.prototype.toLocaleTimeString
        };

        for (const method of Object.keys(dateLocaleMethods)) {
            const original = dateLocaleMethods[method];

            Date.prototype[method] = function (locales, options) {
                const nextOptions = {
                    ...(options ?? {}),
                    timeZone: options?.timeZone ?? TIME_ZONE
                };

                return original.call(this, locales, nextOptions);
            };
        }
    } catch (error) {
        logger.error('Could not override Date locale formatting', error);
    }

    logger.log('Default date formatting timezone set to', TIME_ZONE);
}

export function stop() {
    if (!installed) return;
    installed = false;

    try {
        if (originalDateTimeFormat && Intl.DateTimeFormat !== originalDateTimeFormat) {
            Intl.DateTimeFormat = originalDateTimeFormat;
        }
    } catch (error) {
        logger.error('Could not restore Intl.DateTimeFormat', error);
    }

    try {
        if (dateLocaleMethods) {
            for (const [method, original] of Object.entries(dateLocaleMethods)) {
                Date.prototype[method] = original;
            }
        }
    } catch (error) {
        logger.error('Could not restore Date locale formatting', error);
    }

    logger.log('Timezone formatting override removed');
}
