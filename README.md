# 100-days-of-leetcode
Daily LeetCode Solutions in C++ with Explanations

const B = require("./build.js");
const {
  h1, h2, h3, p, bullet, numbered, calloutBox, image, pageBreak, codeBlock, simpleTable, qa,
  Document, Packer, Paragraph, TextRun, HeadingLevel, AlignmentType,
  Table, TableRow, TableCell, WidthType, ShadingType, BorderStyle,
  ImageRun, LevelFormat, Header, Footer, PageNumber, VerticalAlign,
  DEEP, MED, LIGHT2, LIGHT, WHITE, TEXTC, GREY
} = B;

let c = [];

// ================= TITLE PAGE =================
c.push(
  new Paragraph({ spacing: { before: 700 }, children: [] }),
  new Table({
    width: { size: 100, type: WidthType.PERCENTAGE },
    borders: {
      top: { style: BorderStyle.SINGLE, size: 24, color: DEEP },
      bottom: { style: BorderStyle.SINGLE, size: 24, color: DEEP },
      left: { style: BorderStyle.SINGLE, size: 24, color: DEEP },
      right: { style: BorderStyle.SINGLE, size: 24, color: DEEP },
    },
    rows: [new TableRow({ children: [new TableCell({
      shading: { type: ShadingType.CLEAR, fill: LIGHT },
      margins: { top: 700, bottom: 700, left: 500, right: 500 },
      children: [
        new Paragraph({ alignment: AlignmentType.CENTER, spacing: { after: 200 },
          children: [new TextRun({ text: "THE RELATIONAL MODEL", bold: true, color: DEEP, size: 50 })] }),
        new Paragraph({ alignment: AlignmentType.CENTER, spacing: { after: 400 },
          children: [new TextRun({ text: "Complete Study Notes  |  Beginner to Advanced", italics: true, color: GREY, size: 26 })] }),
        new Paragraph({ alignment: AlignmentType.CENTER, spacing: { after: 120 },
          children: [new TextRun({ text: "Concepts  \u2022  Diagrams  \u2022  Keys & Constraints  \u2022  Algebra  \u2022  Placement Q&A", color: MED, bold: true, size: 22 })] }),
        new Paragraph({ alignment: AlignmentType.CENTER, spacing: { before: 500 },
          children: [new TextRun({ text: "\u2726  \u2726  \u2726", color: MED, size: 30 })] }),
      ],
    })]})],
  }),
  new Paragraph({ spacing: { before: 600 }, alignment: AlignmentType.CENTER,
    children: [new TextRun({ text: "Prepared for exam revision and placement interview preparation", italics: true, color: GREY, size: 20 })] }),
  pageBreak()
);

// ================= TOC =================
c.push(h1("Table of Contents"));
const toc = [
  "1. Introduction to the Relational Model",
  "2. Basic Terminology & Anatomy of a Relation",
  "3. Properties of Relations",
  "4. Keys in the Relational Model",
  "5. Integrity Constraints",
  "6. Relational Schema & Schema Diagrams",
  "7. Relational Algebra",
  "8. Relational Calculus",
  "9. Mapping ER Model to Relational Model",
  "10. Codd's Rules for a Truly Relational System",
  "11. Applications of the Relational Model",
  "12. Quick Revision Table",
  "13. Exam & Placement Interview Q&A",
];
toc.forEach(t => c.push(new Paragraph({ spacing: { after: 90 },
  children: [new TextRun({ text: t, size: 22, color: TEXTC, bold: true })] })));
c.push(pageBreak());

// ================= 1. INTRODUCTION =================
c.push(h1("1. Introduction to the Relational Model"));
c.push(p("The Relational Model was proposed by Dr. E. F. Codd in 1970 in his landmark paper \"A Relational Model of Data for Large Shared Data Banks.\" It represents data as a collection of Relations (tables), where each relation is a set of Tuples (rows), and is grounded in mathematical set theory and first-order predicate logic."));
c.push(calloutBox("Definition to Remember", "The Relational Model organizes data into two-dimensional tables (relations) consisting of rows (tuples) and columns (attributes), with relationships between tables expressed purely through shared data values (keys) \u2014 not physical pointers or links."));

c.push(h2("1.1 Why the Relational Model Dominates"));
["Simple, intuitive tabular structure that is easy to understand and query",
 "Strong mathematical foundation (set theory, predicate logic) enables provably correct query optimization",
 "Data independence \u2014 the logical structure is separate from physical storage",
 "Powerful, standardized query language (SQL) built directly on relational algebra/calculus",
 "Enforces data integrity through well-defined constraints (keys, referential integrity)",
].forEach(t => c.push(bullet(t)));

c.push(h2("1.2 Relational Model vs Other Data Models"));
c.push(simpleTable(
  ["Model", "Structure", "Relationship Handling"],
  [
    ["Hierarchical", "Tree (parent-child)", "Physical parent-child pointers; rigid 1:N only"],
    ["Network", "Graph of records", "Physical links (sets); complex navigation"],
    ["Relational", "Tables of rows & columns", "Logical, via matching key VALUES \u2014 flexible and simple"],
  ],
  [2400, 3200, 3400]
));
c.push(pageBreak());

module.exports = { children: c };
