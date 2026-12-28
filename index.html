/************************************************************
 * OTM QUOTATION ANALYZER
 * VERSION 3
 *
 * River Line Enterprise
 *
 * Main features:
 * 1. OCE
 * 2. NPPI multiplier
 * 3. NPPI Price = OCE × NPPI
 * 4. Dynamic tenderers
 * 5. N-1 known quotation inputs
 * 6. Automatic Nth quotation calculation
 * 7. X / Weighted Average
 * 8. Standard Deviation
 * 9. SLT
 * 10. Tenderer status
 * 11. Saved-workout support through client-side storage
 ************************************************************/


/**
 * Web App entry point.
 */
function doGet() {

  return HtmlService
    .createHtmlOutputFromFile('Index')
    .setTitle('OTM Quotation Analyzer | River Line Enterprise')
    .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL);

}


/**
 * Main tender calculation.
 */
function calculateOTM(data) {

  validateInputData_(data);


  var oce = Number(data.oce);

  var nppi = Number(data.nppi);

  var n = Number(data.n);


  /*
   * NPPI PRICE
   *
   * NPPI Price = OCE × NPPI
   *
   * Example:
   *
   * OCE = 10,000,000
   * NPPI = 0.90
   *
   * NPPI Price = 9,000,000
   */
  var nppiPrice =
    oce * nppi;


  /*
   * Known N-1 percentages.
   */
  var knownPercentages =
    data.percentages.map(function(value) {

      return Number(value);

    });


  /*
   * Convert percentages into actual quotation prices.
   *
   * Example:
   *
   * -10%
   *
   * = OCE × (100 - 10) / 100
   *
   * = OCE × 0.90
   */
  var knownQuotes =
    knownPercentages.map(function(percent) {

      return calculateQuotedPrice_(
        oce,
        percent
      );

    });


  /*
   * Solve unknown Nth quotation.
   */
  var unknownResult =
    solveUnknownQuotation_(
      oce,
      nppiPrice,
      n,
      knownQuotes
    );


  /*
   * Add unknown quotation.
   */
  var allQuotes =
    knownQuotes.slice();

  allQuotes.push(
    unknownResult.awardedQuote
  );


  /*
   * Final statistics.
   */
  var finalCalculation =
    calculateStatistics_(
      allQuotes,
      oce,
      nppiPrice
    );


  /*
   * All percentages.
   */
  var allPercentages =
    knownPercentages.slice();

  allPercentages.push(
    unknownResult.awardedPercentage
  );


  /*
   * Build bidder list.
   */
  var bidders = [];


  for (var i = 0; i < n; i++) {

    var quote =
      allQuotes[i];

    var percentage =
      allPercentages[i];

    var distance =
      quote -
      finalCalculation.slt;

    var status;


    if (
      quote <
      finalCalculation.slt -
      0.005
    ) {

      status = 'ELIMINATED';

    } else {

      status = 'COMPETITIVE';

    }


    bidders.push({

      tenderer: i + 1,

      percentage: percentage,

      quote: quote,

      distance: distance,

      absoluteDistance:
        Math.abs(distance),

      status: status

    });

  }


  /*
   * Eligible bidders.
   */
  var eligible =
    bidders.filter(function(bidder) {

      return bidder.quote >=
        finalCalculation.slt -
        0.005;

    });


  /*
   * Closest to SLT.
   */
  eligible.sort(function(a, b) {

    if (
      Math.abs(
        a.absoluteDistance -
        b.absoluteDistance
      ) < 0.005
    ) {

      return a.quote - b.quote;

    }

    return a.absoluteDistance -
      b.absoluteDistance;

  });


  /*
   * Ranking.
   */
  eligible.forEach(
    function(bidder, index) {

      bidder.rank =
        index + 1;

    }
  );


  /*
   * The calculated Nth tenderer
   * is the proposed quotation.
   */
  var recommendedTenderer =
    unknownResult.tenderer;


  bidders.forEach(function(bidder) {

    if (
      bidder.tenderer ===
      recommendedTenderer
    ) {

      bidder.status =
        'RECOMMENDED';

      bidder.rank = 1;

    }

  });


  return {

    project:
      data.project || '',

    tenderId:
      data.tenderId || '',

    procuringEntity:
      data.procuringEntity || '',

    tenderDate:
      data.tenderDate || '',

    location:
      data.location || '',


    oce:
      oce,

    nppi:
      nppi,

    nppiPrice:
      nppiPrice,

    n:
      n,


    knownQuotes:
      knownQuotes,

    knownPercentages:
      knownPercentages,


    allQuotes:
      allQuotes,

    allPercentages:
      allPercentages,


    average:
      finalCalculation.average,

    weightedAverage:
      finalCalculation.x,

    standardDeviation:
      finalCalculation.sd,

    slt:
      finalCalculation.slt,


    awardedQuote:
      unknownResult.awardedQuote,

    awardedPercentage:
      unknownResult.awardedPercentage,


    differenceFromSLT:
      Math.abs(
        unknownResult.awardedQuote -
        finalCalculation.slt
      ),


    tenderer:
      recommendedTenderer,


    bidders:
      bidders,


    eligibleCount:
      eligible.length,


    eliminatedCount:
      bidders.length -
      eligible.length

  };

}


/**
 * Validate calculation input.
 */
function validateInputData_(data) {

  if (!data) {

    throw new Error(
      'No tender data was received.'
    );

  }


  var oce =
    Number(data.oce);

  var nppi =
    Number(data.nppi);

  var n =
    Number(data.n);


  if (
    !isFinite(oce) ||
    oce <= 0
  ) {

    throw new Error(
      'OCE must be greater than zero.'
    );

  }


  if (
    !isFinite(nppi) ||
    nppi <= 0
  ) {

    throw new Error(
      'NPPI must be greater than zero.'
    );

  }


  if (
    !Number.isInteger(n) ||
    n < 2
  ) {

    throw new Error(
      'Number of tenderers must be at least 2.'
    );

  }


  if (
    !Array.isArray(data.percentages) ||
    data.percentages.length !==
    n - 1
  ) {

    throw new Error(
      'Exactly N-1 quotation values are required.'
    );

  }


  data.percentages.forEach(
    function(value, index) {

      var number =
        Number(value);


      if (!isFinite(number)) {

        throw new Error(
          'Invalid quotation percentage for Tenderer ' +
          (index + 1) +
          '.'
        );

      }

    }
  );

}


/**
 * Convert quotation percentage to
 * actual quoted price.
 *
 * -10 means 10% below OCE.
 *
 * +5 means 5% above OCE.
 */
function calculateQuotedPrice_(
  oce,
  percentage
) {

  return oce *
    (100 + percentage) /
    100;

}


/**
 * Calculate statistics.
 *
 * X =
 *
 * 0.5 × Average
 * +
 * 0.2 × OCE
 * +
 * 0.3 × NPPI Price
 *
 *
 * Sd =
 *
 * sqrt[
 *   Σ(xi-X)^2 / N
 * ]
 *
 *
 * SLT =
 *
 * X - Sd
 */
function calculateStatistics_(
  quotes,
  oce,
  nppiPrice
) {

  var n =
    quotes.length;


  var sum = 0;


  quotes.forEach(function(q) {

    sum += q;

  });


  var average =
    sum / n;


  /*
   * Weighted average.
   */
  var x =
    0.5 * average +
    0.2 * oce +
    0.3 * nppiPrice;


  /*
   * Standard deviation.
   */
  var squaredSum = 0;


  quotes.forEach(function(q) {

    var difference =
      q - x;


    squaredSum +=
      difference *
      difference;

  });


  var sd =
    Math.sqrt(
      squaredSum / n
    );


  /*
   * SLT.
   */
  var slt =
    x - sd;


  return {

    average:
      average,

    x:
      x,

    sd:
      sd,

    slt:
      slt

  };

}


/**
 * Solve the unknown Nth quotation.
 *
 * We search for the quotation on the
 * eligible side of SLT:
 *
 *     Q >= SLT(Q)
 *
 * and try to make:
 *
 *     Q - SLT(Q)
 *
 * as small as possible.
 */
function solveUnknownQuotation_(
  oce,
  nppiPrice,
  n,
  knownQuotes
) {


  var minQuote = 0;

  var maxQuote = oce;


  /**
   * Evaluate a candidate quotation.
   */
  function evaluate(q) {

    var quotes =
      knownQuotes.slice();

    quotes.push(q);


    return calculateStatistics_(
      quotes,
      oce,
      nppiPrice
    );

  }


  /*
   * Function:
   *
   * f(Q) = Q - SLT(Q)
   */
  var fMin =
    minQuote -
    evaluate(minQuote).slt;


  var fMax =
    maxQuote -
    evaluate(maxQuote).slt;


  var bestQuote;


  /*
   * If root exists, use binary search.
   */
  if (
    fMin * fMax <= 0
  ) {

    var low =
      minQuote;

    var high =
      maxQuote;


    for (
      var iteration = 0;
      iteration < 150;
      iteration++
    ) {

      var mid =
        (low + high) / 2;


      var fMid =
        mid -
        evaluate(mid).slt;


      if (
        Math.abs(fMid) <
        0.000001
      ) {

        bestQuote =
          mid;

        break;

      }


      if (
        fMin * fMid <= 0
      ) {

        high =
          mid;

        fMax =
          fMid;

      } else {

        low =
          mid;

        fMin =
          fMid;

      }

    }


    if (
      bestQuote ===
      undefined
    ) {

      bestQuote =
        (low + high) / 2;

    }

  } else {

    /*
     * High resolution fallback.
     */
    var steps =
      200000;


    var bestGap =
      Infinity;


    for (
      var i = 0;
      i <= steps;
      i++
    ) {

      var q =
        minQuote +
        (
          maxQuote -
          minQuote
        ) *
        i /
        steps;


      var calc =
        evaluate(q);


      var gap =
        q - calc.slt;


      if (
        gap >= 0 &&
        gap < bestGap
      ) {

        bestGap =
          gap;

        bestQuote =
          q;

      }

    }


    if (
      bestQuote ===
      undefined
    ) {

      bestQuote =
        maxQuote;

    }

  }


  /*
   * Refinement.
   */
  var refinement =
    oce / 1000;


  for (
    var pass = 0;
    pass < 10;
    pass++
  ) {

    var start =
      Math.max(
        minQuote,
        bestQuote -
        refinement
      );


    var end =
      Math.min(
        maxQuote,
        bestQuote +
        refinement
      );


    var localBest =
      bestQuote;


    var localGap =
      Infinity;


    var localSteps =
      500;


    for (
      var j = 0;
      j <= localSteps;
      j++
    ) {

      var q2 =
        start +
        (
          end -
          start
        ) *
        j /
        localSteps;


      var calc2 =
        evaluate(q2);


      var gap2 =
        q2 -
        calc2.slt;


      if (
        gap2 >= 0 &&
        gap2 < localGap
      ) {

        localGap =
          gap2;

        localBest =
          q2;

      }

    }


    bestQuote =
      localBest;


    refinement /=
      10;

  }


  /*
   * Convert final quotation
   * back to percentage.
   */
  var percentage =
    (
      bestQuote /
      oce -
      1
    ) * 100;


  return {

    tenderer:
      n,

    awardedQuote:
      bestQuote,

    awardedPercentage:
      percentage

  };

}

/**
 * Independent exact-price quotation test.
 * Unlike calculateOTM(), this does not generate an unknown N-th quote.
 */
function calculateTest(data) {

  if (!data) throw new Error('No test data was received.');

  var oce = Number(data.oce);
  var nppi = Number(data.nppi);
  var quotes = Array.isArray(data.quotes)
    ? data.quotes.map(function(v){ return Number(v); })
    : [];

  if (!isFinite(oce) || oce <= 0) throw new Error('OCE must be greater than zero.');
  if (!isFinite(nppi) || nppi <= 0) throw new Error('NPPI must be greater than zero.');
  if (!quotes.length) throw new Error('At least one quotation price is required.');

  quotes.forEach(function(q,i){
    if (!isFinite(q) || q < 0) {
      throw new Error('Invalid quotation price for Tenderer ' + (i + 1) + '.');
    }
  });

  var n = quotes.length;
  var nppiPrice = oce * nppi;
  var average = quotes.reduce(function(a,b){return a+b;},0) / n;
  var x = 0.5 * average + 0.2 * oce + 0.3 * nppiPrice;

  var squared = 0;
  quotes.forEach(function(q){
    var d = q - x;
    squared += d * d;
  });

  var sd = Math.sqrt(squared / n);
  var slt = x - sd;

  var bidders = quotes.map(function(q,index){
    var distance = q - slt;
    return {
      tenderer:index + 1,
      quote:q,
      percentage:((q / oce) - 1) * 100,
      distance:distance,
      absoluteDistance:Math.abs(distance),
      status:q >= slt - 0.005 ? 'ELIGIBLE' : 'ELIMINATED',
      rank:null
    };
  });

  var eligible = bidders.filter(function(b){return b.status === 'ELIGIBLE';});

  eligible.sort(function(a,b){
    if (Math.abs(a.absoluteDistance - b.absoluteDistance) < 0.005) {
      return a.quote - b.quote;
    }
    return a.absoluteDistance - b.absoluteDistance;
  });

  eligible.forEach(function(b,index){b.rank=index + 1;});

  var winner = eligible.length ? eligible[0] : null;

  if (winner) {
    bidders.forEach(function(b){
      if (b.tenderer === winner.tenderer) {
        b.status = 'RECOMMENDED';
        b.rank = 1;
      }
    });
  }

  return {
    oce:oce,
    nppi:nppi,
    nppiPrice:nppiPrice,
    n:n,
    quotes:quotes,
    average:average,
    weightedAverage:x,
    standardDeviation:sd,
    slt:slt,
    bidders:bidders,
    winner:winner,
    eligibleCount:eligible.length,
    eliminatedCount:n-eligible.length
  };
}
